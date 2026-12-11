---
name: whydah-testwebapp-login-flow-decision-logic
description: Maps every branch of LoginController.hello() (userticket vs cookie vs neither, LoginController.java:61-115) to its actual outcome — the duplicated cookie-resolution block, the userticket-length(<=3)-is-treated-as-absent case, and why the `userToken.length() > 10` success gate can't actually distinguish a valid user from a merely-reachable token service given SSOHelper's response-reading bug. Use this when changing hello()'s branching, adding a new condition or redirect to the login-vs-cookie decision, or debugging why /hello redirects to login (or throws instead of redirecting) in a case that looks like it should have succeeded.
---

# LoginController.hello()'s branching: userticket vs cookie vs neither

`hello()` (`src/main/java/net/whydah/sso/web/LoginController.java:61-115`) is the only method
in this controller with real decision logic — it's the sole handler for `/hello`, the page every
redirect in this app eventually lands back on. This skill is about the *shape of the branching*:
which condition is checked in what order, where the two cookie-resolution code paths diverge from
each other, and what each terminal `return` actually means. It assumes you already know how the
cookie is read/written (`whydah-testwebapp-cookie-session-pattern`) and how the SSOHelper HTTP
calls work (`whydah-testwebapp-sso-handshake-and-response-bug`) — this is about when each of
those fires, not how they work.

## The two top-level conditions

```java
if (userticket != null && userticket.length() > 3) {          // line 66
    ...                                                        // ticket branch, with a nested
                                                                // cookie fallback inside it
} else if (RequestHelper.hasRightCookie(request)) {            // line 97
    ...                                                        // cookie-only branch
}
return REDIRECT_TO_LOGIN_SERVICE;                               // line 114, the catch-all
```

**A `userticket` param of length 0-3 is silently treated as if it were absent.** It fails the
`length() > 3` test at line 66, so execution falls straight to the `else if` at line 97 — the
ticket is never looked up at all, with no log line noting that a ticket was supplied but ignored.
If you're debugging "why didn't it even try my ticket", check its length before anything else.

## Inside the ticket branch: a second, nested decision (lines 66-95)

1. Resolve by ticket: `ssoHelper.getUserTokenByTicket(applicationTokenXml, userticket)` (line 69).
2. If that result's `.length() > 10` (line 71) → success, return `"hello"`.
3. Otherwise, **fall back to the cookie** (line 78: `RequestHelper.hasRightCookie(request)`) —
   even though a userticket was supplied and didn't work, a valid local cookie still wins.
4. If the cookie resolves (`.length() > 10`, line 84) → success, return `"hello"`.
5. If the cookie doesn't resolve → `RequestHelper.removeUserTokenCookie(...)` then
   `REDIRECT_TO_LOGIN_SERVICE` (lines 90-91).
6. If there's no cookie either (step 3's `hasRightCookie` was false) → execution falls out of the
   nested `if` entirely and hits `return REDIRECT_TO_LOGIN_SERVICE` at **line 95** — not line 114.
   The cookie is *not* touched in this case, since `removeUserTokenCookie` is only reachable from
   inside the `hasRightCookie` branch.

## The `else if` branch: cookie-only (lines 97-112)

This is reached only when there was no usable `userticket` at all. It re-implements steps 3-5
above almost verbatim:

```java
} else if (RequestHelper.hasRightCookie(request)) {
    ...
    String userToken = ssoHelper.getUserTokenByTokenID(ssoHelper.logonApplication(), userTokenIDFromCookie);
    if (userToken.length() > 10) {
        ... return "hello";
    } else {
        RequestHelper.removeUserTokenCookie(request, response);
        return REDIRECT_TO_LOGIN_SERVICE;
    }
}
```

**Lines 78-93 and 97-112 are two copies of the same cookie-resolution logic**, one nested inside
the ticket branch (reached when a ticket was *supplied but failed*) and one at the top level
(reached when no ticket was supplied at all, or the short-ticket case above). They read the same
cookie, call the same `getUserTokenByTokenID`, and apply the same `length() > 10` gate — but they
are not calling a shared helper, so a fix applied to one (e.g. a different length threshold, an
added null-check) has to be made to both, or they drift. The only difference between the two
copies today is the `GREETING` text they set beforehand ("Resolving user from Cookie!\n" in both,
actually — so even that's identical; the duplication is total).

## Every failure path converges on the same redirect

There are four `return REDIRECT_TO_LOGIN_SERVICE` statements in `hello()` (lines 91, 95, 110,
114, all the same constant) and **zero** returns of `REDIRECT_TO_LOGOUT_SERVICE` from this
method — that constant is only ever returned from `locallogout()` (line 133), a different
endpoint entirely. So from `hello()`'s point of
view there are only two outcomes: render `"hello"` with a resolved user token, or redirect to the
SSO login service. There is no intermediate "show an error page" state — a failed ticket, a failed
cookie, and "nothing was presented at all" are all indistinguishable to the client; they all just
bounce back to login.

## The `length() > 10` gate isn't really validating the user

`getUserTokenByTicket`/`getUserTokenByTokenID` have a response-reading bug documented in
`whydah-testwebapp-sso-handshake-and-response-bug`: on every HTTP call that completes without
throwing, they return `httpResponse.getEntity().getContent().toString()` — the `InputStream`
object's own `toString()`, not its body — which looks like
`"org.apache.http.conn.EofSensorInputStream@3a4f2c1"` and is essentially always longer than 10
characters, success or failure, valid user or garbage ticket. That means the `.length() > 10`
checks in `hello()` (lines 71, 84, 103) are not actually testing "did this resolve to a real
user" — they're closer to "did the token-service HTTP call return *something* without throwing."
`XpathHelper.getRealName(userToken)` then fails to parse that string as XML and quietly returns
`""`, but `hello()` still returns `"hello"` and treats it as a success. In the current state of
this codebase, as long as the configured `tokenServiceUri` is reachable and answers, `hello()`
will almost always take the success path — real validation of the ticket/cookie content doesn't
actually happen at this layer. Don't read these branches as an auth check when debugging; they
mostly only *fail* on network-level problems, not on bad/expired tokens.

## Unhandled `null` → NPE instead of the intended redirect

The one thing the `.length()` calls can't survive is the token-service call actually throwing
(`ConnectException`, `SSLHandshakeException`, or any other `Exception` inside
`getUserTokenByTicket`/`getUserTokenByTokenID` — `SSOHelper.java:70-78`, `105-109`, `136-140`),
which makes those methods return `null` instead of a garbage string. `hello()` never null-checks
before calling `.length()` on the result (lines 71, 84, 103), so a token-service outage turns into
an uncaught `NullPointerException` thrown out of `hello()` — not the clean
`REDIRECT_TO_LOGIN_SERVICE` the rest of the method's design implies. If `/hello` is returning a
500 instead of bouncing to the login page, check whether the token service was reachable for that
specific request before assuming the ticket/cookie itself was bad.

## Model attributes are set before the outcome is known

`model.addAttribute(ModelHelper.GREETING, "Resolving user from userticket!\n")` (line 67) and the
"...from Cookie!\n" variants (lines 79, 98) are set *before* the resolution call that could still
fail and redirect instead. Harmless in practice — a `redirect:` return discards the model — but if
you ever change one of these branches to render a page on failure instead of redirecting, these
optimistic `GREETING` values will be wrong for the failure case unless you overwrite them too.

## Checklist for touching this method

- Know which of the two near-identical cookie blocks (78-93 vs 97-112) you're actually in before
  changing behavior — a fix to one does not apply to the other automatically.
- A `userticket` param of 1-3 characters behaves exactly like "no ticket" — don't assume any
  non-null ticket reaches the ticket-resolution call.
- `REDIRECT_TO_LOGOUT_SERVICE` is never returned from here; don't go looking for a logout path
  inside `hello()`.
- The `length() > 10` success gate is a network-reachability check in practice, not a token
  validity check, until the underlying `SSOHelper` bug is fixed.
- A thrown exception inside the SSOHelper calls surfaces here as an NPE, not a redirect — treat an
  unhandled error on `/hello` as a token-service-reachability symptom first.
