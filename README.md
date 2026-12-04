# Camptocamp ASGI Utils

This package provides a set of utilities to help you build ASGI applications with Python.

## Stack

Stack that we consider that the project uses:

- [FastAPI](https://github.com/fastapi/fastapi)
- [uvicorn](https://www.uvicorn.org/)
- [SQLAlchemy](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)
- [Redis](https://redis.readthedocs.io/en/stable/examples/asyncio_examples.html)
- [Prometheus FastAPI Instrumentator](https://github.com/trallnag/prometheus-fastapi-instrumentator)
- [Sentry](https://docs.sentry.io/platforms/python/integrations/fastapi/)
- [Pydantic settings](https://docs.pydantic.dev/latest/usage/settings/)

## Scaffold

The repository provides a [Cookiecutter](https://cookiecutter.readthedocs.io/) template for
bootstrapping a new FastAPI application with `c2casgiutils`:

```bash
pip install cookiecutter
cookiecutter https://github.com/camptocamp/c2casgiutils --directory scaffold
```

Cookiecutter will prompt for the project name (`project_slug`) and description, then generate a
ready-to-use project directory. Start the application with:

```bash
cd <project_slug>
docker compose up --build
```

See [`scaffold/README.md`](scaffold/README.md) for the full setup guide.

## Uvicorn and proxies (Docker/Kubernetes)

The scaffold Dockerfile uses `uvicorn` to start the application. Typical flags include:

- `--host=0.0.0.0` to bind on all interfaces inside the container.
- `--port=8080` to expose the HTTP port.
- `--log-config=/app/logging.yaml` to load the logging configuration.

See the Uvicorn settings reference for the full list of options: https://www.uvicorn.org/settings/

### Forwarded headers handling (Reverse proxy)

When the app runs behind a reverse proxy (Kubernetes Ingress, Traefik, nginx, etc.) you should trust forwarded headers.

If the `Host` header has the right values you can use the option provided by Uvicorn:

```bash
--proxy-headers --forwarded-allow-ips=*
```

- `--proxy-headers` makes Uvicorn trust `X-Forwarded-Proto`, `X-Forwarded-For`, and related headers.
- `--forwarded-allow-ips=*` allows forwarded headers from any upstream proxy. If you know your proxy IPs, prefer a
  strict list instead of `*` to harden the configuration.

If the `Host` header is not correct, for example with Apache and the default configuration,
the header `X-Forwarded-Host` or `Forwarded` should also be interpreted.

In that case, `ForwardedHeadersMiddleware` is required.

To use the [RFC7239](https://www.rfc-editor.org/rfc/rfc7239) `Forwarded` header, set `C2C__PROXY_HEADERS__TYPE=forwarded`.
Or use `C2C__PROXY_HEADERS__TYPE=x-forwarded` to trust `X-Forwarded-*`.

Use `C2C__PROXY_HEADERS__TRUSTED_HOSTS=...` to restrict which proxy IPs are trusted (use `*` only if you must).

Note: when `--proxy-headers` is enabled, Uvicorn updates the client address before
`ForwardedHeadersMiddleware` runs. That means `trusted_hosts` is matched against the updated
client address, not the direct peer connection. If you want this middleware to validate the
direct proxy IP, run Uvicorn without `--proxy-headers` and rely on the middleware instead.

## Installation

```bash
pip install c2casgiutils[all]
```

Add in your application:

```python
import c2casgiutils
from c2casgiutils import broadcast
from c2casgiutils import config
from prometheus_client import start_http_server
from prometheus_fastapi_instrumentator import Instrumentator
from contextlib import asynccontextmanager


@asynccontextmanager
async def _lifespan(main_app: FastAPI) -> None:
    """Handle application lifespan events."""

    _LOGGER.info("Starting the application")
    await c2casgiutils.startup(main_app)

    yield


app = FastAPI(title="My fastapi_app application", lifespan=_lifespan)

app.mount("/c2c", c2casgiutils.app)

# For security headers (and compression)

# Add TrustedHostMiddleware (should be first)
app.add_middleware(
    TrustedHostMiddleware,
    allowed_hosts=["*"],  # Configure with specific hosts in production
)

# Add GZipMiddleware
app.add_middleware(GZipMiddleware, minimum_size=1000)

# Set all CORS origins enabled
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.add_middleware(
    headers.ArmorHeaderMiddleware,
    headers_config={
        "http": {"headers": {"Strict-Transport-Security": None} if not config.settings.http else {}},
    },
)

# Optional: trust host/port from forwarded proxy headers
if config.settings.proxy_headers.type != "none":
    app.add_middleware(
        headers.ForwardedHeadersMiddleware,
        trusted_hosts=config.settings.proxy_headers.trusted_hosts,
        headers_type=config.settings.proxy_headers.type,
    )

# Get Prometheus HTTP server port from environment variable 9000 by default
start_http_server(config.settings.prometheus.port)

instrumentator = Instrumentator(should_instrument_requests_inprogress=True)
instrumentator.instrument(app)
```

## Broadcasting

To use the broadcasting you should do something like this:

```python
import c2casgiutils
from c2casgiutils.broadcast import MissingAnswer
from c2casgiutils.broadcast import types as broadcast_types
from typing import Protocol


class EchoResponse(BaseModel):
    """Response from broadcast endpoint."""

    result: list[dict[str, Any]] | None = None


class EchoHandlerProto(Protocol):
    async def __call__(
        self, *, message: str
    ) -> list[broadcast_types.BroadcastResponse[EchoResponse] | MissingAnswer] | None: ...


# Late assignment
echo_handler: EchoHandlerProto = None  # type: ignore[assignment]


# Create a handler that will receive broadcasts
async def _echo_handler(*, message: str) -> EchoResponse:
    """Echo handler for broadcast messages."""
    return EchoResponse(message="Broadcast echo: " + message)


# Subscribe the handler to a channel on module import
@asynccontextmanager
async def _lifespan(main_app: FastAPI) -> None:
    """Handle application lifespan events."""

    _LOGGER.info("Starting the application")
    await c2casgiutils.startup(main_app)

    # Register the echo handler
    global echo_handler  # pylint: disable=global-statement
    echo_handler = await broadcast.decorate(_echo_handler, expect_answers=True)

    yield
```

Then you can use the `echo_handler` function you will have the response of all the registered applications.

## Health checks

The `health_checks` module provides a flexible system for checking the health of various components of your application. Health checks are exposed through a REST API endpoint at `/c2c/health` and are also integrated with Prometheus metrics.

### Basic Usage

To initialize health checks in your application:

```python
from c2casgiutils import health_checks

# Add Redis health check
health_checks.FACTORY.add(health_checks.Redis(tags=["liveness", "redis", "all"]))

# Add SQLAlchemy database connection check
from sqlalchemy.ext.asyncio import async_sessionmaker, AsyncSession

health_checks.FACTORY.add(health_checks.SQLAlchemy(Session=your_async_sessionmaker, tags=["database", "all"]))

# Add Alembic migration version check
health_checks.FACTORY.add(
    health_checks.Alembic(
        Session=your_async_sessionmaker, config_file="alembic.ini", tags=["migrations", "database", "all"]
    )
)
```

### Available Health Checks

The package provides several built-in health check implementations:

1. **Redis**: Checks connectivity to Redis by pinging both master and slave instances
2. **SQLAlchemy**: Verifies database connectivity by executing a simple query
3. **Alembic**: Ensures the database schema is up-to-date with the latest migrations

### Custom Health Checks

You can create custom health checks by extending the `Check` base class:

```python
from c2casgiutils.health_checks import Check, Result


class MyCustomCheck(Check):
    async def check(self) -> Result:
        # Your check logic here
        try:
            # Perform your check...
            return Result(status_code=200, payload={"message": "Everything is fine!"})
        except Exception as e:
            return Result(status_code=500, payload={"error": str(e)})


# Add your custom check
health_checks.FACTORY.add(MyCustomCheck(tags=["custom", "all"]))
```

### Filtering Health Checks

Health checks can be filtered using tags or names:

- **Tags**: Add relevant tags when creating a check to categorize it
- **API Filtering**: Use query parameters to filter checks when calling the API:
  - `/c2c/health?tags=database,critical` - Run only checks with "database" or "critical" tags
  - `/c2c/health?name=Redis` - Run only the Redis check

### Prometheus Integration

Health check results are automatically exported to Prometheus metrics via the `health_checks_failure` gauge, allowing you to monitor and alert on health check failures.

## Middleware

### Headers Middleware

The `ArmorHeaderMiddleware` provides automatic security headers configuration for your ASGI application. It allows you to configure headers based on request netloc (host:port) and path patterns.

#### Basic Usage

```python
from c2casgiutils.headers import ArmorHeaderMiddleware

# Use default security headers
app.add_middleware(ArmorHeaderMiddleware)

# Or with custom configuration
app.add_middleware(ArmorHeaderMiddleware, headers_config=your_custom_config)
```

#### Default Security Headers

The middleware comes with sensible security defaults including:

- **Content-Security-Policy**: Restricts resource loading to prevent XSS attacks
- **X-Frame-Options**: Prevents clickjacking by denying iframe embedding
- **Strict-Transport-Security**: Forces HTTPS connections (disabled for localhost)
- **X-Content-Type-Options**: Prevents MIME-type sniffing
- **Referrer-Policy**: Controls referrer information sent with requests
- **Permissions-Policy**: Restricts access to browser features like geolocation
- **X-DNS-Prefetch-Control**: Disables DNS prefetching
- **Expect-CT**: Certificate Transparency enforcement
- **Origin-Agent-Cluster**: Isolates origin agent clusters
- **Cross-Origin policies**: CORP, COOP, COEP for cross-origin protection

#### Custom Configuration

You can configure headers based on request patterns:

```python
from c2casgiutils.headers import ArmorHeaderMiddleware

headers_config = {
    "api_endpoints": {
        "path_match": r"^/api/.*",  # Regex pattern for paths
        "headers": {"Access-Control-Allow-Origin": "*", "X-Custom-Header": "api-value"},
        "order": 1,  # Processing order
    },
    "admin_section": {
        "netloc_match": r"^admin\..*",  # Regex for host matching
        "path_match": r"^/admin/.*",
        "headers": {"X-Robots-Tag": "noindex, nofollow"},
        "status_code": 200,  # Only apply for specific status code
        "order": 2,
    },
    "success_responses": {
        "headers": {"Cache-Control": ["public", "max-age=3600"]},
        "status_code": (200, 299),  # Apply for a range of status codes (200-299)
        "order": 3,
    },
    "api_methods": {
        "path_match": r"^/api/.*",
        "methods": ["GET", "HEAD"],  # Only apply for specific HTTP methods
        "headers": {"Cache-Control": ["public", "max-age=3600"]},
        "order": 4,
    },
    "remove_header": {
        "headers": {
            "Server": None  # Remove header by setting to None
        }
    },
}

app.add_middleware(ArmorHeaderMiddleware, headers_config=headers_config)
```

#### Header Value Types

Headers support multiple value types:

```python
headers_config = {
    # String value
    "X-Custom": "value",
    # List (joined with "; ")
    "Cache-Control": ["no-cache", "no-store", "must-revalidate"],
    # Dictionary (for complex headers like CSP)
    "Content-Security-Policy": {
        "default-src": ["'self'"],
        "script-src": ["'self'", "https://cdn.example.com"],
        "style-src": ["'self'", "'unsafe-inline'"],
    },
    # List (joined with ", ") for Permissions-Policy
    "Permissions-Policy": ["geolocation=()", "microphone=()"],
    # Remove header
    "Unwanted-Header": None,
}
```

#### Using Nonce with Content-Security-Policy

For dynamic content that requires inline scripts or styles, using nonces is more secure than `'unsafe-inline'`. A nonce is a random value that must match between the CSP header and the `script`/`style` tags.

```python
from c2casgiutils import headers

# Configure CSP with nonce
custom_config = {
    "my_page": {
        "path_match": r"^/my-page/?",
        "headers": {
            "Content-Security-Policy": {
                "default-src": ["'self'"],
                "script-src": ["'self'", headers.CSP_NONCE],
                "style-src": ["'self'", headers.CSP_NONCE],
            }
        },
    }
}
```

In your endpoint, pass the nonce to the template

```python
from fastapi.templating import Jinja2Templates

# Configure templates
templates = Jinja2Templates(directory=str(Path(__file__).parent / "templates"))

return templates.TemplateResponse(
    "index.html.jinja2",
    {
        "request": request,
        "nonce": getattr(request.state, "nonce", ""),
    },
)
```

In your HTML template, add the nonce attribute

```html
<script nonce="{{ nonce }}">
  ...
</script>
<style nonce="{{ nonce }}">
  ...
</style>
```

#### Special Localhost Handling

The middleware automatically disables `Strict-Transport-Security` for localhost to facilitate development.

#### Status Code Configuration

You can apply headers conditionally based on response status codes:

- Apply to a single status code: `"status_code": 200`
- Apply to a range of status codes: `"status_code": (200, 299)` (for all 2xx success responses)

This feature is useful for adding caching headers only to successful responses, or special headers for specific error codes.

#### HTTP Method Filtering

You can configure headers to be applied only for specific HTTP methods:

```python
{
    "api_post_endpoints": {
        "path_match": r"^/api/.*",
        "methods": ["POST", "PUT", "PATCH"],  # Only apply for these methods
        "headers": {"Cache-Control": "no-store"},
    },
    "api_get_endpoints": {
        "path_match": r"^/api/.*",
        "methods": ["GET", "HEAD"],  # Only apply for GET and HEAD requests
        "headers": {"Cache-Control": ["public", "max-age=3600"]},
    },
}
```

This allows for fine-grained control over which headers are applied based on the request method, useful for implementing different caching strategies for read vs. write operations.

#### Content-Security-Policy and security considerations

With the default CSP your html application will not work, to make it working without impacting the security Of the other pages you should add in the `headers_config` something like this:

```python
from c2casgiutils import headers

{
    "my_page": {
        "path_match": r"^your-path/?",
        "headers": {
            "Content-Security-Policy": {
                "default-src": ["'self'"],
                "script-src-elem": ["'self'", ...],
                "style-src-elem": ["'self'", ...],
            }
        },
        "order": 1,
    }
}
```

And do the same for other headers.

#### Cache-Control Header

The `Cache-Control` header can be configured to control caching behavior for different endpoints. You can specify it as a string, list, or dictionary:

```python
{
    "api_endpoints": {
        "path_match": r"^/api/.*",
        "headers": {
            "Cache-Control": ["public", "max-age=3600"]  # Cache for 1 hour
        },
        "order": 1,
    }
}
```

By default the middleware will not set any `Cache-Control` header, so you should explicitly configure it to enable caching.

## Authentication

The package also provides authentication utilities for GitHub-based authentication and API key validation. See the `auth.py` module for detailed configuration options.

## Prometheus Metrics

To enable Prometheus metrics in your FastAPI application, you can use the `prometheus_fastapi_instrumentator` package. Here's how to set it up:

```python
from c2casgiutils import config
from prometheus_client import start_http_server
from prometheus_fastapi_instrumentator import Instrumentator

# Get Prometheus HTTP server port from environment variable 9000 by default
start_http_server(config.settings.prometheus.port)

instrumentator = Instrumentator(should_instrument_requests_inprogress=True)
instrumentator.instrument(app)
```

## Sentry Integration

To enable error tracking with Sentry in your application:

```python
import os
import sentry_sdk

# Initialize Sentry if the URL is provided
if config.settings.sentry.dsn or "SENTRY_DSN" in os.environ:
    _LOGGER.info("Sentry is enabled with URL: %s", config.settings.sentry.url or os.environ.get("SENTRY_DSN"))
    sentry_sdk.init(
        **{k: v for k, v in config.settings.sentry.model_dump().items() if v is not None and k != "tags"}
    )

    for tag, value in config.settings.sentry.tags.items():
        sentry_sdk.set_tag(tag, value)
```

Sentry will automatically capture exceptions and errors in your FastAPI application. For more advanced usage, refer to the [Sentry Python SDK documentation](https://docs.sentry.io/platforms/python/) and [FastAPI integration guide](https://docs.sentry.io/platforms/python/integrations/fastapi/).

## Command-line Interface

The package includes some helpers to initialize applications from the command line. See the `cli.py` module for more details.

```python
from c2casgiutils import cli
import asyncio
from argparse import ArgumentParser


async def main_() -> None:
    """Main entry point for CLI."""

    parser = ArgumentParser(description="My Application CLI")
    cli.add_arguments(parser)
    args = parser.parse_args()
    await cli.init(args)

    # Initialize Sentry if the URL is provided
    if config.settings.sentry.dsn or "SENTRY_DSN" in os.environ:
        _LOGGER.info(
            "Sentry is enabled with URL: %s", config.settings.sentry.dsn or os.environ.get("SENTRY_DSN")
        )
        sentry_sdk.init(
            **{k: v for k, v in config.settings.sentry.model_dump().items() if v is not None and k != "tags"}
        )

        for tag, value in config.settings.sentry.tags.items():
            sentry_sdk.set_tag(tag, value)

    if c2casgiutils.config.settings.prometheus.port is not None:
        prometheus_client.start_http_server(c2casgiutils.config.settings.prometheus.port)


# This method is required for console_scripts entry point
def main() -> None:
    """Main entry point for CLI."""
    asyncio.run(main_())


if __name__ == "__main__":
    main()
```

## Configuration types

The `c2casgiutils.config` module provides reusable annotated types to use in your own
`pydantic-settings` classes. They all accept the raw environment variable string and convert it
to the expected Python type.

```python
from typing import Annotated

from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict

from c2casgiutils.config import (
    Duration,
    IntList,
    Path,
    SiUnit,
    SiUnitInt,
    StringList,
    parse_duration,
    parse_path,
    parse_si_unit,
    parse_si_unit_int,
)


class Settings(BaseSettings):
    """Application settings."""

    timeout: Annotated[Duration, Field(description="Request timeout")] = parse_duration("30s")
    log_max_size: Annotated[SiUnit, Field(description="Max size of a log file")] = parse_si_unit("10M")
    node_max_old_space_size: Annotated[SiUnitInt, Field(description="Node.js --max-old-space-size")] = (
        parse_si_unit_int("3G")
    )
    template_dir: Annotated[Path, Field(description="Templates directory")] = parse_path("/app/templates")
    modules: Annotated[StringList, Field(description="Enabled modules")] = []
    priorities: Annotated[IntList, Field(description="Queue priorities")] = []

    model_config = SettingsConfigDict(env_prefix="MY_APP__", env_nested_delimiter="__")
```

> [!IMPORTANT]
> Pydantic does **not** validate the default values. A default must be wrapped in the matching
> `parse_*` helper (`parse_duration(...)`, `parse_si_unit(...)`, `parse_si_unit_int(...)`,
> `parse_path(...)`) otherwise the field keeps the raw type of the expression, e.g. a `str`
> instead of an `anyio.Path`.

### `Duration`

A `datetime.timedelta` parsed from the ISO 8601 format (`PT3H`, `P30D`), from the short format
(`2h30`, `1w2d3h4m5s`) or from a plain number of seconds (`300`). The supported units are
`w` (weeks), `d` (days), `h` (hours), `m` (minutes) and `s` (seconds); when the last number has
no unit it takes the next logical unit (`2h30` = 2h30m).

### `SiUnit` and `SiUnitInt`

A `float` (resp. an `int`) parsed from a number optionally followed by an SI prefix, optionally
followed by the binary marker `i`, optionally followed by a single unit letter that is ignored
(`B`, `o`, ...). `SiUnitInt` rounds the result to the nearest integer, and stays exact for very
large values (`1Q` gives exactly `10**30`).

All the [SI decimal prefixes](https://fr.wikipedia.org/wiki/Pr%C3%A9fixes_du_Syst%C3%A8me_international_d%27unit%C3%A9s)
are supported:

| Prefix | `Q` | `R` | `Y` | `Z` | `E` | `P` | `T` | `G` | `M` | `k` | `h` | `da` | – | `d` | `c` | `m` | `µ` | `n` | `p` | `f` | `a` | `z` | `y` | `r` | `q` |
| ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---- | - | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Name | quetta | ronna | yotta | zetta | exa | peta | tera | giga | mega | kilo | hecto | deca | – | deci | centi | milli | micro | nano | pico | femto | atto | zepto | yocto | ronto | quecto |
| Factor | 10³⁰ | 10²⁷ | 10²⁴ | 10²¹ | 10¹⁸ | 10¹⁵ | 10¹² | 10⁹ | 10⁶ | 10³ | 10² | 10¹ | 1 | 10⁻¹ | 10⁻² | 10⁻³ | 10⁻⁶ | 10⁻⁹ | 10⁻¹² | 10⁻¹⁵ | 10⁻¹⁸ | 10⁻²¹ | 10⁻²⁴ | 10⁻²⁷ | 10⁻³⁰ |

The binary [IEC prefixes](https://fr.wikipedia.org/wiki/Pr%C3%A9fixe_binaire) are also supported
with a base of 1024 instead of 10: `Ki` (kibi), `Mi` (mebi), `Gi` (gibi), `Ti` (tebi),
`Pi` (pebi), `Ei` (exbi), `Zi` (zebi) and `Yi` (yobi).

> [!NOTE]
> The decimal prefixes are case sensitive, as in the SI: `10M` is 10'000'000 (mega) while `10m`
> is 0.01 (milli). `K` is accepted as a non-SI alias of `k` (kilo), `u` as an ASCII alias of
> `µ` (micro), and `ki` as an alias of `Ki` (kibi).

Examples: `1000`, `1k`, `1KiB`, `10M`, `1.5G`, `2Go`, `500MiB`, `5cm`, `1da`, `3µs`.

### `Path`

An [`anyio.Path`](https://anyio.readthedocs.io/en/stable/fileio.html) instead of a
`pathlib.Path`, so that all the file system accesses done with the value are asynchronous.
It accepts a string or any `os.PathLike` and is serialized back to a string.

### `StringList`, `IntList` and `FloatList`

A `list[str]` (resp. `list[int]`, `list[float]`) parsed from a comma-separated environment
variable value, e.g. `MY_APP__MODULES=alpha,beta`.

## Environment variables

See: https://github.com/camptocamp/c2casgiutils/blob/master/c2casgiutils/config.py

<!-- generated env. vars. start -->
### `C2C__REDIS__URL`

*Optional*, default value: `None`

Redis connection URL

### `C2C__REDIS__OPTIONS`

*Optional*, default value: `{}`

Redis connection options, e.g. 'socket_timeout=5,ssl=True'.

### `C2C__REDIS__SENTINELS`

*Optional*, default value: `None`

Redis Sentinels

### `C2C__REDIS__SERVICENAME`

*Optional*, default value: `None`

Redis service name for Sentinel

### `C2C__REDIS__DB`

*Optional*, default value: `0`

Redis database number

### `C2C__REDIS__BROADCAST_PREFIX`

*Optional*, default value: `broadcast_api_`

Redis prefix for broadcast channels

### `C2C__PROMETHEUS__PREFIX`

*Optional*, default value: `c2casgiutils_`

Prefix for Prometheus metrics

### `C2C__PROMETHEUS__PORT`

*Optional*, default value: `9000`

Port for Prometheus metrics

### `C2C__SENTRY__DSN`

*Optional*, default value: `None`

Sentry DSN

### `C2C__SENTRY__DEBUG`

*Optional*, default value: `False`

Enable Sentry debug mode

### `C2C__SENTRY__RELEASE`

*Optional*, default value: `None`

Sentry release version

### `C2C__SENTRY__ENVIRONMENT`

*Optional*, default value: `production`

Sentry environment

### `C2C__SENTRY__DIST`

*Optional*, default value: `None`

Sentry distribution

### `C2C__SENTRY__SAMPLE_RATE`

*Optional*, default value: `1.0`

Sample rate for error events

### `C2C__SENTRY__IGNORE_ERRORS`

*Optional*, default value: `[]`

List of exception class names to ignore

### `C2C__SENTRY__MAX_BREADCRUMBS`

*Optional*, default value: `100`

Maximum number of breadcrumbs to capture

### `C2C__SENTRY__ATTACH_STACKTRACE`

*Optional*, default value: `False`

Attach stack trace to all messages

### `C2C__SENTRY__DATA_COLLECTION`

*Optional*, default value: `None`

Fine-grained control over the data collected by Sentry, e.g. `C2C__SENTRY__DATA_COLLECTION__FRAME_CONTEXT_LINES=0` (or the JSON '{"frame_context_lines": 0}') to disable the source context, or {"stack_frame_variables": false} to not include the local variables. This replaces the `send_default_pii`, `event_scrubber`, `include_source_context` and `include_local_variables` options removed in the Sentry SDK 3.x.

### `C2C__SENTRY__ADD_FULL_STACK`

*Optional*, default value: `False`

Add full stack trace to events

### `C2C__SENTRY__MAX_STACK_FRAMES`

*Optional*, default value: `100`

Maximum number of stack frames to capture

### `C2C__SENTRY__SERVER_NAME`

*Optional*, default value: `None`

Server name for Sentry events

### `C2C__SENTRY__PROJECT_ROOT`

*Optional*, default value: `<working_directory>`

Root directory of the project

### `C2C__SENTRY__IN_APP_INCLUDE`

*Optional*, default value: `[]`

List of module prefixes that are in the app

### `C2C__SENTRY__IN_APP_EXCLUDE`

*Optional*, default value: `[]`

List of module prefixes that are not in the app

### `C2C__SENTRY__MAX_REQUEST_BODY_SIZE`

*Optional*, default value: `medium`

Maximum request body size to capture

### `C2C__SENTRY__MAX_VALUE_LENGTH`

*Optional*, default value: `1024`

Maximum length of values in event payloads

### `C2C__SENTRY__CA_CERTS`

*Optional*, default value: `None`

Path to alternative CA bundle file in PEM format

### `C2C__SENTRY__SEND_CLIENT_REPORTS`

*Optional*, default value: `True`

Send client reports to Sentry

### `C2C__SENTRY__TAGS`

*Optional*, default value: `{}`

Default tags for Sentry events, loaded from environment variables with prefix `C2C__SENTRY__TAG_` to set tags. The tag name will be the part after the prefix, converted to lowercase. For example, `C2C__SENTRY__TAG_SERVICE=my-service` will set a tag named `service` (lowercase) with value `my-service`.

### `C2C__AUTH__JWT__SECRET`

*Optional*, default value: `None`

JWT secret key

### `C2C__AUTH__JWT__ALGORITHM`

*Optional*, default value: `HS256`

JWT algorithm (default: HS256)

### `C2C__AUTH__JWT__COOKIE__NAME`

*Optional*, default value: `c2c-jwt-auth`

Authentication cookie name

### `C2C__AUTH__JWT__COOKIE__AGE`

*Optional*, default value: `PT168H`

Authentication cookie age (default: 7 days)

### `C2C__AUTH__JWT__COOKIE__SAME_SITE`

*Optional*, default value: `lax`

SameSite attribute for the JWT cookies (state and auth token). Defaults to 'lax' to support OAuth and other redirect-based login flows that rely on the cookie being sent on top-level navigation from external sites. Use 'strict' for stronger CSRF protection when such flows are not required.

#### Possible values

`lax`, `strict`, `none`

### `C2C__AUTH__JWT__COOKIE__SECURE`

*Optional*, default value: `True`

Whether the JWT cookie should be secure

### `C2C__AUTH__JWT__COOKIE__PATH`

*Optional*, default value: `None`

Path for the JWT cookie (default: the c2c index path)

### `C2C__AUTH__SECRET`

*Optional*, default value: `None`

Secret key for trivial authentication (not secure)

### `C2C__AUTH__GITHUB__REPOSITORY`

*Optional*, default value: `None`

GitHub repository for authentication

### `C2C__AUTH__GITHUB__ACCESS_TYPE_READ_ONLY`

*Optional*, default value: `pull`

GitHub access type required for read-only operations

#### Possible values

`pull`, `push`, `admin`

### `C2C__AUTH__GITHUB__ACCESS_TYPE_READ_WRITE`

*Optional*, default value: `push`

GitHub access type required for read-write operations

#### Possible values

`pull`, `push`, `admin`

### `C2C__AUTH__GITHUB__ACCESS_TYPE_ADMIN`

*Optional*, default value: `admin`

GitHub access type required for admin operations

#### Possible values

`pull`, `push`, `admin`

### `C2C__AUTH__GITHUB__AUTHORIZE_URL`

*Optional*, default value: `https://github.com/login/oauth/authorize`

GitHub OAuth authorization URL

### `C2C__AUTH__GITHUB__TOKEN_URL`

*Optional*, default value: `https://github.com/login/oauth/access_token`

GitHub OAuth token URL

### `C2C__AUTH__GITHUB__USER_URL`

*Optional*, default value: `https://api.github.com/user`

GitHub user API URL

### `C2C__AUTH__GITHUB__REPO_URL`

*Optional*, default value: `https://api.github.com/repos`

GitHub repository API URL

### `C2C__AUTH__GITHUB__CLIENT_ID`

*Optional*, default value: `None`

GitHub OAuth client ID

### `C2C__AUTH__GITHUB__CLIENT_SECRET`

*Optional*, default value: `None`

GitHub OAuth client secret

### `C2C__AUTH__GITHUB__SCOPE`

*Optional*, default value: `repo`

GitHub OAuth scope

### `C2C__AUTH__GITHUB__PROXY_URL`

*Optional*, default value: `None`

GitHub proxy URL

### `C2C__AUTH__GITHUB__STATE_COOKIE`

*Optional*, default value: `c2c-state`

GitHub state cookie name

### `C2C__AUTH__GITHUB__STATE_COOKIE_AGE`

*Optional*, default value: `PT10M`

GitHub state cookie age (default: 10 minutes)

### `C2C__AUTH__GITHUB__ACCESS_TOKEN_EXPIRATION_MARGIN`

*Optional*, default value: `PT1M`

Safety margin applied before checking GitHub access token expiration. Accepts ISO 8601 durations (e.g.: `PT1M`), short format (e.g.: `10m`), or seconds (e.g.: `300`).

### `C2C__AUTH__TEST__USERNAME`

*Optional*, default value: `None`

Test username

### `C2C__TOOLS__LOGGING__REDIS_PREFIX`

*Optional*, default value: `c2c_logging_level_`

Redis prefix for logging settings

### `C2C__TOOLS__LOGGING__APPLICATION_MODULE`

*Optional*, default value: `c2casgiutils`

Application module name for logging

### `C2C__PROXY_HEADERS__TYPE`

*Optional*, default value: `none`

Proxy headers mode: 'none' disables host/proto rewriting, 'x-forwarded' trusts X-Forwarded-* headers, 'forwarded' trusts RFC7239 Forwarded header

#### Possible values

`none`, `x-forwarded`, `forwarded`

### `C2C__PROXY_HEADERS__TRUSTED_HOSTS`

*Optional*, default value: `['127.0.0.1']`

Trusted proxy client hosts/networks. Accepts comma-separated string or list (e.g. '127.0.0.1,10.0.0.0/8' or '*').

### `C2C__HTTP`

*Optional*, default value: `False`

The application is running in HTTP mode to be used for development only (default: False)

### `C2C__ROUTE_PREFIX`

*Optional*, default value: `/`

Route prefix for the application, should start and end with a '/'
<!-- generated env. vars. end -->
