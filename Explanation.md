## What was the bug?

`HttpClient.request` only refreshed the OAuth2 token when `oauth2Token` was `null` or an expired `OAuth2Token` instance. If `oauth2Token` was a plain object with token-like fields, the client skipped refresh and never attached an `Authorization` header.

## Why did it happen?

The logic combined a truthiness check with `instanceof OAuth2Token`. A non-null plain object is truthy but not an `OAuth2Token` instance, so it bypassed the refresh condition and also failed the later `instanceof` check when constructing the header. This left the client in an inconsistent state with no valid token or auth header.

## Why does your fix actually solve it?

The condition now treats anything that is not an `OAuth2Token` instance, or any expired `OAuth2Token`, as invalid and forces a refresh before making an API request. This guarantees that, for `api: true`, the client always holds a fresh `OAuth2Token` and emits a correct `Authorization` header, while preserving behavior for the previously working cases.

## One realistic case / edge case the tests still don’t cover

The tests do not cover concurrent or repeated calls where another piece of code might mutate `oauth2Token` between requests (for example, multiple overlapping API calls in different parts of an application). Handling cross-request race conditions and shared mutable state would require a broader design change and is out of scope for these unit tests.

