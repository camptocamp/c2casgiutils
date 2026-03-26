# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- **GitHub token authentication**: Added support for GitHub Personal Access Token (PAT) authentication via the `Authorization: Bearer <token>` HTTP header. AI agents and other clients can now authenticate programmatically without going through the OAuth web flow. The token is validated by calling the GitHub `/user` API.
- **Read-only, read-write and admin access levels**: Replaced the single `access_type` setting with `access_type_read_only` (default: `pull`), `access_type_read_write` (default: `push`), and `access_type_admin` (default: `admin`) to allow finer-grained access control. The set log level endpoint now requires read-write access, while read-only operations (viewing headers, logging levels) only require read-only access.
- **Auth method tracking**: Added `AuthMethod` enum and `type` field to `AuthInfo` to indicate how the user authenticated (`github_oauth`, `github_bearer`, `secret`, `test`, `none`).
- **SiUnit and SiUnitInt types**: Added `SiUnit` (`float`) and `SiUnitInt` (`int`) types that parse a number followed by an SI prefix, e.g. `10M`, `1.5G`, `500MiB`, `5cm`. All the SI decimal prefixes are supported, from `Q` (quetta, 10³⁰) to `q` (quecto, 10⁻³⁰), as well as the binary IEC prefixes (`Ki`, `Mi`, `Gi`, `Ti`, `Pi`, `Ei`, `Zi`, `Yi`) with a base of 1024. The prefixes are case sensitive (`10M` is mega, `10m` is milli), `K` is accepted as an alias of `k` and a trailing unit letter is ignored (`1KiB`, `2Go`). The parsing is done with exact arithmetic, so `SiUnitInt` does not lose precision on very large values (`1Q` gives exactly `10**30`).
- **Path type**: Added a `Path` type that is validated into an `anyio.Path` instead of a `pathlib.Path`, so that the file system accesses done with the value are asynchronous. It accepts a string or any `os.PathLike` and is serialized back to a string.
- **Configuration types documentation**: Added a `Configuration types` section in the README describing `Duration`, `SiUnit`, `SiUnitInt`, `Path`, `StringList`, `IntList` and `FloatList`.
- **Headers**: Added `HTTPSRedirectMiddleware` that redirects HTTP to HTTPS while bypassing requests from `localhost` (matching `^localhost(:\d+)?$`), allowing Kubernetes liveness/readiness probes to work over plain HTTP.

### Changed

- **GitHub auth settings**: The `C2C__AUTH__GITHUB__ACCESS_TYPE` environment variable has been replaced by `C2C__AUTH__GITHUB__ACCESS_TYPE_READ_ONLY`, `C2C__AUTH__GITHUB__ACCESS_TYPE_READ_WRITE`, and `C2C__AUTH__GITHUB__ACCESS_TYPE_ADMIN`.
- **Auth dependency ergonomics**: Added `require_read_only_access`, `require_read_write_access`, `require_admin_access`, `check_read_only_access`, `check_read_write_access`, and `check_admin_access` helpers with separate access levels.
- **GitHub access types as enum**: `GitHubAccessType` is now a `StrEnum` (`pull`, `push`, `admin`) instead of a plain string.
- **Sentry SDK 3 support**: The `sentry-sdk` dependency is now `>=3,<4`, and the published package metadata enforces this range so that incompatible Sentry SDK versions fail at install time instead of at runtime.

### Removed

- **Sentry options removed in Sentry SDK 3**: The `C2C__SENTRY__SEND_DEFAULT_PII`, `C2C__SENTRY__EVENT_SCRUBBER`, `C2C__SENTRY__INCLUDE_SOURCE_CONTEXT` and `C2C__SENTRY__INCLUDE_LOCAL_VARIABLES` settings have been removed, following the removal of the corresponding `sentry_sdk.init()` options in Sentry SDK 3 (passing them now raises `TypeError: Unknown option`). Use the new `data_collection` setting instead, as a JSON object in `C2C__SENTRY__DATA_COLLECTION` or with nested variables like `C2C__SENTRY__DATA_COLLECTION__FRAME_CONTEXT_LINES`: `{"frame_context_lines": 0}` replaces `include_source_context=false`, `{"stack_frame_variables": false}` replaces `include_local_variables=false`, and it also replaces `send_default_pii` and `event_scrubber`, see the [Sentry SDK 3 migration guide](https://docs.sentry.io/platforms/python/migration/2.x-to-3.x). Note that the Sentry SDK 3 defaults match the previous c2casgiutils defaults (source context and local variables are collected).

## [0.13.1] - 2026-07-23

### Changed

- **GitHub display name**: Fallback to user login when GitHub display name is null.

## [0.13.0] - 2026-07-14

### Added

- **Duration type**: Added `Duration` type with short format and ISO 8601 duration parsing support.
- **Redis options parsing**: Moved Redis options parsing to `config.py` as a computed field.

## [0.12.0] - 2026-07-07

### Changed

- **StringList type**: Added `StringList` type alias with `BeforeValidator` to parse comma-separated environment variable values into `list[str]`, applied to `Sentry.ignore_errors`, `Sentry.in_app_include`, `Sentry.in_app_exclude`, and `ProxyHeaders.trusted_hosts`.
- **Async I/O compliance**: Replaced `aiofiles` usage in CLI logging config loading with `anyio.Path`, and removed direct `aiofiles` dependency from project metadata.
- **Auth dependency ergonomics**: Added injectable `AccessContext` helpers with the methods `require_access`, `require_admin_access`, `check_access` and `check_admin_access` to simplify route protection code.
- **GitHub auth sessions**: GitHub OAuth sessions now attempt to refresh expired access tokens automatically. If refresh is unavailable or fails, the auth cookie is cleared so users are logged out instead of remaining logged-in without repository permissions.
- **GitHub auth expiration**: Added a configurable token expiration safety margin with `C2C__AUTH__GITHUB__ACCESS_TOKEN_EXPIRATION_MARGIN` (ISO 8601 duration, default `PT1M`) and removed duplicate token-refresh checks inside `check_access_config`.

## [0.11.0] - 2026-04-17

### Added

- **Headers**: Added `ForwardedHeadersMiddleware` to rewrite request host/scheme/port from trusted proxy headers for correct absolute URL generation.
- **Settings**: Added proxy headers settings:
  - `C2C__PROXY_HEADERS__TYPE` with values `none` (default), `x-forwarded`, `forwarded`
  - `C2C__PROXY_HEADERS__TRUSTED_HOSTS` as a comma-separated list of trusted proxy clients/networks

### Changed

- **Scaffold**: The generated FastAPI application now conditionally enables `ForwardedHeadersMiddleware` from `config.settings.proxy_headers`.
- **Acceptance app**: The acceptance application now conditionally enables `ForwardedHeadersMiddleware` from `config.settings.proxy_headers`.

### Migration Guide

If you want to enable proxy host/proto/port rewriting in your project, add this code in your `main.py` (after your existing middleware setup):

```python
app.add_middleware(
    headers.ArmorHeaderMiddleware,
    headers_config={"http": {"headers": {"Strict-Transport-Security": None}}} if config.settings.http else {},
)

if config.settings.proxy_headers.type != "none":
    app.add_middleware(
        headers.ForwardedHeadersMiddleware,
        trusted_hosts=config.settings.proxy_headers.trusted_hosts,
        headers_type=config.settings.proxy_headers.type,
    )
```

Then configure your environment, for example:

```bash
export C2C__PROXY_HEADERS__TYPE=x-forwarded
export C2C__PROXY_HEADERS__TRUSTED_HOSTS=127.0.0.1,10.0.0.0/8
```

## [0.7.0] - 2026-03-11

### Breaking Changes & Migration Guide

#### Application

Changes have been made to the example application structure and configuration. If you are maintaining an application based on this template, please apply the following changes:

1.  **Environment Variables (HTTP Mode)**:
    The management of HTTP mode (development) has been standardized.
    - **Change**: Replace the `HTTP` environment variable with `C2C__HTTP`.
    - **In `docker-compose.yaml`**:
      ```diff
      -      - HTTP=True
      +      - C2C__HTTP=True
      ```
    - **In the code (`main.py`)**: Use `config.settings.http` instead of reading `os.environ["HTTP"]`.

2.  **Sentry Configuration**:
    The `Sentry` configuration object now includes a `tags` field which must not be passed directly to `sentry_sdk.init()`.
    - **Action**: Update Sentry initialization to exclude tags from the `init` call and set them separately.
    - **Code (`main.py`)**:

    ```python
    if config.settings.sentry.dsn or "SENTRY_DSN" in os.environ:
        # ... logs ...
        # Filter out None values and 'tags' from the init call
        sentry_config = config.settings.sentry.model_dump()
        sentry_init_args = {k: v for k, v in sentry_config.items() if v is not None and k != "tags"}
        sentry_sdk.init(**sentry_init_args)

        # Set tags separately
        for tag, value in config.settings.sentry.tags.items():
            sentry_sdk.set_tag(tag, value)
    ```

3.  **Broadcast Handler**:
    **BREAKING CHANGE**: The `broadcast.decorate` function now enforces keyword-only arguments for the decorated function.
    - **Action**: Check all calls to functions wrapped via `await broadcast.decorate(...)` and ensure they use keyword arguments.
    - **Action**: Update handler signatures to enforce keyword arguments (recommended).
    - **Example (`api.py`)**:

    ```python
    # Update the handler signature
    async def __echo_handler(*, message: str) -> dict[str, Any]:  # Add *,
        """Echo handler for broadcast messages."""
        return {"message": "Broadcast echo: " + message}


    _echo_handler = None


    async def startup(main_app: FastAPI) -> None:
        """Initialize application on startup."""
        del main_app  # Unused parameter, but required
        global _echo_handler
        _echo_handler = await broadcast.decorate(__echo_handler, expect_answers=True)


    # Call
    await _echo_handler(message="coucou")  # Mandatory: _echo_handler("coucou") will no longer work
    ```

4.  **Middleware Configuration**:
    If you use `ArmorHeaderMiddleware`, update the condition based on HTTP mode.
    - **Code (`main.py`)**:

    ```python
    app.add_middleware(
        headers.ArmorHeaderMiddleware,
        headers_config={"http": {"headers": {"Strict-Transport-Security": None}}}
        if not config.settings.http  # Use config settings
        else {},
    )
    ```

### Added

- **Headers**: Added support for `Content-Security-Policy` Nonce.
- **Headers**: Added support for `Content-Security-Policy-Report-Only` header.
- **Headers**: Can match on `Content-Type`.
- **Sentry**: Added support for Sentry tags in configuration.
- **CLI**: Added helper for command line applications.
- **Broadcast**: Allows broadcasting on non-async functions.
- **Broadcast**: Supports Pydantic models in parameters and results.
- **Auth**: Improved error handling when the JWT secret is not provided.

### Changed

- **Settings**: Added more environment variables to settings.
