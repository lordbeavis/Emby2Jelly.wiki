Welcome to the Emby2Jelly wiki!
# Modernize authentication for Jellyfin 12.x compatibility

## Background

The original Emby2Jelly codebase was written against Emby/Jellyfin APIs from around 2020 and relied heavily on authentication using the following pattern:

- `api_key` request headers
- `?api_key=` query string parameters embedded in request URLs

Modern Jellyfin installations no longer consistently accept this authentication method for all endpoints. When testing against Jellyfin 12.4, requests to endpoints such as `/Users` returned HTTP 401 Unauthorized even when a valid API key was supplied.

A manual authentication test using a `MediaBrowser Token` authorization header successfully returned HTTP 200 responses, confirming that the server was reachable and that the API key itself was valid.

## Changes made

### Added MediaBrowser authorization helper

Introduced a reusable authentication helper:

```python
auth_headers(api_key)
```

which generates modern Jellyfin authorization headers:

```http
Authorization: MediaBrowser Token="API_KEY"
```

along with appropriate content negotiation headers.

### Replaced legacy authentication headers

Replaced request headers of the form:

```python
{
    "accept": "application/json",
    "api_key": API_KEY
}
```

with calls to:

```python
auth_headers(API_KEY)
```

throughout the codebase.

### Removed API key query parameters

Removed query-string authentication from API requests:

```text
?api_key=...
```

and migrated requests to rely entirely on authorization headers.

This reduces exposure of credentials in URLs and aligns with current Jellyfin authentication practices.

### Updated URL generation

Several request URLs were refactored after removal of embedded API keys.

Affected endpoints include:

- Users
- User item lookups
- User library enumeration
- Played item synchronization
- User creation requests

### Added troubleshooting visibility

Additional debugging and testing was performed during migration to identify authentication failures and determine endpoint compatibility with Jellyfin 12.4.

## Motivation

The primary goal of this change is to restore basic compatibility with modern Jellyfin servers where the original authentication implementation fails with HTTP 401 responses.

## Notes

This commit focuses on authentication modernization only.

While the updated authentication successfully communicates with Jellyfin 12.4 servers, additional endpoint-specific compatibility changes may still be required because some user-management and playback-related endpoints have evolved since the original 2020 release.

Further testing against current Jellyfin releases is recommended before production use.