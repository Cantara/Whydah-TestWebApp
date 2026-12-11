---
name: whydah-testwebapp-cookie-session-pattern
description: Explains how RequestHelper and LoginController read, write and clear the test_whydahusertoken cookie that stands in for a local session in this test webapp, including two cookie-clearing code paths that disagree (one expires the cookie, the other just blanks it for 100000 seconds) and the fact that no code path in this repo ever writes a real token ID into the cookie. Use this when touching login/logout/session behavior in LoginController or RequestHelper, debugging why a "logged out" session reappears, or adding a new endpoint that needs to read or clear the local session cookie.
---

# TestWebApp's local session cookie (`test_whydahusertoken`)

This app keeps no server-side session. The only thing standing in for "is this user still
logged in locally" is one cookie, named by the constant
`RequestHelper.USER_TOKEN_REFERENCE_NAME = "test_whydahusertoken"`
(`src/main/java/net/whydah/sso/web/util/RequestHelper.java:19`). Everything below lives in
exactly two files — `RequestHelper.java` and `LoginController.java` — confirmed by
`grep -rn "Cookie" src/main/java` returning hits only from those two.

## Reading the cookie

`RequestHelper.getUserTokenCookie(request)` (`RequestHelper.java:66-80`) linear-scans
`request.getCookies()` and matches the name with `equalsIgnoreCase`. Two callers build on it:

- `hasRightCookie(request)` → `getUserTokenCookie(request) != null` (line 82-84)
- `getUserTokenIdFromCookie(request)` → `cookie.getValue()` or `null` (line 86-92)

`LoginController.hello()` (`LoginController.java:61-115`) is the only reader. It treats the
cookie's **value** as if it were a real Whydah user-token ID: when there's no usable
`userticket` query param, it calls `RequestHelper.getUserTokenIdFromCookie(request)` and feeds
that straight into `ssoHelper.getUserTokenByTokenID(...)` (lines 80-81, 99-100) to re-resolve a
full user token from the STS.

**Rough edge — nothing in this repo ever sets that value to a real token ID.** Grepping for
`Cookie` and for the FreeMarker views (`src/main/resources/webapp/sso/*.ftl`) turns up no code
path that writes an actual user-token ID into this cookie; the only two places that touch the
cookie's value (below) write either the cookie's own name-constant or an empty string into it.
If you're chasing a bug where `hello()` never takes the "resolve from Cookie" branch
successfully, this is why — don't assume the cookie-write side exists somewhere else in this
codebase without re-checking; it was not found here.

## Clearing the cookie — two different implementations, two different behaviors

**1. `RequestHelper.removeUserTokenCookie(request, response)`** (`RequestHelper.java:56-64`),
called from `hello()` when a cookie-resolved token turns out stale (`LoginController.java:90`,
`109`):
```java
Cookie cookie = getUserTokenCookie(request);   // fetch the real, existing cookie first
if (cookie != null) {
    cookie.setValue(USER_TOKEN_REFERENCE_NAME); // write "test_whydahusertoken" into itself...
    cookie.setMaxAge(0);                        // ...then mark it for immediate expiry...
    cookie.setValue("");                        // ...then immediately overwrite with "" instead
    response.addCookie(cookie);
}
```
`setMaxAge(0)` is the part that actually works — the browser drops the cookie regardless of
the value sent. The two `setValue` calls before `addCookie` are dead writes: the first is
immediately clobbered by the second, so the cookie's name never makes it to the client either
way. If you're reading this method expecting the cookie to ever carry its own name as a value,
it doesn't — track `setValue` calls in order, the last one wins.

**2. `LoginController.logout()` at `/locallogout`** (`LoginController.java:122-134`) does its
own, independent, from-scratch clear instead of reusing `removeUserTokenCookie`:
```java
String userTokenId = RequestHelper.getUserTokenIdFromCookie(request); // read old value first

Cookie cookie = new Cookie(RequestHelper.USER_TOKEN_REFERENCE_NAME, "localhost"); // value="localhost" (!)
cookie.setValue(RequestHelper.USER_TOKEN_REFERENCE_NAME); // overwrite value → "test_whydahusertoken"
cookie.setMaxAge(100000);
cookie.setValue("");                                       // overwrite again → ""
response.addCookie(cookie);
return REDIRECT_TO_LOGOUT_SERVICE + '&' + RequestHelper.USER_TOKEN_REFERENCE_NAME + '=' + userTokenId;
```
Three sequential writes to the same `Cookie` object before it's ever sent (constructor value
`"localhost"` → `setValue(USER_TOKEN_REFERENCE_NAME)` → `setValue("")`), same dead-write pattern
as above, but **`setMaxAge(100000)` instead of `setMaxAge(0)`**. This does *not* expire the
cookie — it tells the browser to keep an empty-valued `test_whydahusertoken` cookie around for
~27.8 hours. Compare against `removeUserTokenCookie`'s `setMaxAge(0)`, which is the one that
actually deletes it. A commented-out `//cookie.setDomain("localhost")` right below the
constructor call is a strong hint the `"localhost"` string passed as the constructor's *value*
argument (`Cookie(String name, String value)`) was meant to be a *domain* instead — as written,
it's dead anyway since the next line overwrites the value.

**Net effect:** `/locallogout` reads the stale token ID for the outbound STS logout redirect,
sends it as a query param, but leaves behind an empty (not expired) local cookie rather than
clearing it the way `hello()`'s own cleanup path does. If "local session doesn't actually end on
logout" ever gets reported, check whether the two clear paths have drifted further apart, this
`setMaxAge` mismatch is the known starting point.

## Other things to know before touching this

- `getUserTokenCookie` has two stray `System.out.println` debug lines (`RequestHelper.java:68,
  74`) printing `cookies` (the array object, not its contents — prints a hashcode) and each
  cookie's name. Harmless but noisy; don't mistake them for meaningful logging, and don't copy
  the pattern — this file otherwise uses SLF4J (`log`).
- Cookie name matching is case-insensitive (`equalsIgnoreCase`, line 75) but the name is always
  written as the exact constant, so this only matters if a client/proxy rewrites cookie-name
  casing.
- Neither clear path calls `cookie.setPath(...)`; both rely on the servlet container's default
  path behavior, so a cookie set from a different path than `/locallogout`/`/hello` may not be
  the one actually cleared.
