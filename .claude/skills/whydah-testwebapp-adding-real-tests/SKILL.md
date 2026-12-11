---
name: whydah-testwebapp-adding-real-tests
description: Explains why the two existing tests (CookieTest, EnvironmentTest) can never fail, and gives concrete patterns — a real IAM_CONFIG property-file override seam for pointing SSOHelper at a stub token service, a known response-parsing bug that any new SSOHelper test will immediately hit, and zero-infra XpathHelper unit tests — for writing tests that actually exercise LoginController/SSOHelper/XpathHelper. Use this whenever asked to add, fix, or extend tests in Whydah-TestWebApp, or to explain why CI "passing" here doesn't mean anything.
---

# Writing real tests for Whydah-TestWebApp

`src/test/java/net/whydah/sso/web/` has exactly two test classes, and neither can fail no matter
what the production code does. Don't extend their pattern — read why they're broken, then use the
patterns below instead.

## Why the existing tests are vestigial

**`CookieTest.testCookie()` / `testMultipleCookie()`** (lines 210–246): the whole test body is wrapped
in `try { ... } catch (Exception ioe) { assertTrue("Unable to connect to server", true); }`. The
catch asserts `true` is `true` — it passes on *any* exception, including "couldn't connect to
`ServerRunner.TESTURL` (`http://localhost:9990/test/action`)". If the connection succeeds, the method
falls through to `testCookieStore()`, which only ever calls `System.out.println` — no `assertX` call
anywhere in that method either. Net effect: this class passes whether or not a server is running on
9990, and would pass even if `storeCookies`/`setCookies` were deleted.

**`EnvironmentTest.testGetHost()`** (6 lines total): calls `RequestHelper.getHost()` and
`System.out.printf(...)`. Zero `assert*` calls. It passes as long as `getHost()` doesn't throw.

Neither test touches `LoginController`, `SSOHelper`, or `XpathHelper` — the classes that actually
contain the SSO logic.

## Easiest real win: unit-test XpathHelper directly, no HTTP at all

`XpathHelper` (`src/main/java/net/whydah/sso/web/util/XpathHelper.java`) is pure string-in/string-out
XML parsing with no network dependency, so it needs no stubbing, no Spring context, no server. The
exact XPath expressions it evaluates (verified from source) are:

| Method | Expression |
|---|---|
| `getUserTokenId` | `/usertoken/@id` |
| `getLifespan` | `/usertoken/lifespan` |
| `getTimestamp` | `/usertoken/timestamp` |
| `getRealName` | `/usertoken/firstname` + `" "` + `/usertoken/lastname` |
| `getAppTokenIdFromAppToken` | `/applicationtoken/params/applicationtokenID[1]` |

A literal fixture that exercises all of them:

```java
String userTokenXml =
    "<usertoken id=\"tok-123\">" +
    "<lifespan>3600</lifespan>" +
    "<timestamp>2026-12-11T00:00:00Z</timestamp>" +
    "<firstname>Ada</firstname><lastname>Lovelace</lastname>" +
    "</usertoken>";

assertEquals("tok-123", XpathHelper.getUserTokenId(userTokenXml));
assertEquals("Ada Lovelace", XpathHelper.getRealName(userTokenXml));
```

Gotchas specific to this class, all from reading the `catch` blocks:
- Every method swallows `Exception` broadly and returns `""` on failure — it never throws. A test
  for malformed/non-XML input should assert on the empty-string return, not expect an exception.
- `getRealName` on unparseable input returns `" "` (a single space — empty firstname + literal
  `" "` + empty lastname), **not** `""`. If you assert `isEmpty()` here on bad input you'll get a
  false failure; assert `.trim().isEmpty()` or `equals(" ")` instead.
- `getUserTokenId` passes a bare `""` through `null` input (`userTokenXml == null` short-circuits to
  `""` before parsing is attempted) — same empty-string contract either way, so you don't need to
  special-case null vs. malformed in assertions.

## The real seam for stubbing the token service: `IAM_CONFIG`, not a mock

`SSOHelper` (`src/main/java/net/whydah/sso/web/util/SSOHelper.java`) is not designed for injection:
`tokenServiceResource`/`BASE_URI` are built once in the constructor from whatever `tokenServiceUri`
string is passed in, and every HTTP call (`logonApplication`, `getUserTokenByTicket`,
`getUserTokenByTokenID`) creates its own `new DefaultHttpClient()` inline — there's no `HttpClient`
field to swap out. `LoginController` makes this worse for controller-level tests: `ssoHelper` is a
`final` field built inside the constructor (`new SSOHelper(tokenServiceUri)`, line 58) with no
setter and no constructor parameter, so you cannot hand `LoginController` a fake `SSOHelper` at all.

Both `tokenServiceUri` (in `SSOHelper`) and `myUri`/`ssoLoginWebappUri` (in `LoginController`) come
from `AppConfig.readProperties()` (`src/main/java/net/whydah/sso/config/AppConfig.java`), which:
1. Loads `testwebapp.<MODE>.properties` from the classpath first (`MODE` = `TEST` or
   `TEST_LOCALHOST`, selected via the `IAM_MODE` system property/env var — see
   `ApplicationMode.java`). Both shipped files
   (`src/main/resources/testwebapp.TEST.properties`,
   `src/main/resources/testwebapp.TEST_LOCALHOST.properties`) hardcode
   `tokenservice=http://localhost:9998/tokenservice/` — a real port that nothing is listening on in
   CI.
2. **Then**, if the `IAM_CONFIG` system property is set to a file path, loads that file on top,
   overwriting any key it contains (`AppConfig.IAM_CONFIG_KEY = "IAM_CONFIG"`).

That second step is the only seam available. To point `SSOHelper`/`LoginController` at a stub
server, write a temp properties file containing just `tokenservice=http://localhost:<port>/` and set
`System.setProperty(AppConfig.IAM_CONFIG_KEY, thatFile.getAbsolutePath())` **before** constructing
`SSOHelper`/`LoginController` — property loading happens once, synchronously, in the constructor.
`CookieTest.beforeClass()` already shows the sibling pattern for `IAM_MODE`
(`System.setProperty(ApplicationMode.IAM_MODE_KEY, ApplicationMode.TEST_L)`); do the same for
`IAM_CONFIG`.

For the stub server itself, nothing in the repo provides one — `pom.xml`'s only test-scope
dependency is `junit:junit:4.13.2` (no Mockito, no WireMock). Either add a test dependency
(e.g. `wiremock-jre8` or `mockito-core`) or use the JDK's own `com.sun.net.httpserver.HttpServer`
bound to an ephemeral port (`new InetSocketAddress(0)`), which needs no new dependency and is enough
to answer the three POST paths (`/logon`, `/user/<id>/get_usertoken_by_userticket`,
`/user/<id>/get_usertoken_by_usertokenid`).

## The bug you'll hit immediately: response bodies aren't actually read

Once you do stub the token service and assert on the parsed result, the first thing you'll discover
is that `SSOHelper` doesn't read the HTTP response body. All three HTTP methods end with:

```java
String responseAsString = httpResponse.getEntity().getContent().toString();
```

(`logonApplication` line 67, `getUserTokenByTicket` line 102, `getUserTokenByTokenID` line 133).
`getContent()` returns an `InputStream`; calling `.toString()` on it gives the stream object's
default `Object.toString()` (something like
`org.apache.http.conn.EofSensorInputStream@6bf2d564`), **not** the bytes written by your stub. So:

- Asserting `assertEquals(stubbedXmlBody, ssoHelper.logonApplication())` will fail even with a
  correctly-wired stub — not because your stub is wrong, but because production code never reads it.
- Downstream, `XpathHelper.getAppTokenIdFromAppToken()` then tries to parse that
  `...EofSensorInputStream@...` string as XML, fails, logs, and returns `""` (per the swallow-and-return-empty
  contract above) — so `getUserTokenByTicket`'s URL path ends up as
  `.../user/` + `""` + `/get_usertoken_by_userticket` (a double slash, missing ID segment), which is
  worth asserting on explicitly if you're writing a regression test for current behavior rather than
  intended behavior.

Decide up front which you're testing: a regression test that pins today's broken parsing (assert the
`Object.toString()` garbage and the resulting empty applicationTokenId), or a test for the fix
(swap in `org.apache.http.util.EntityUtils.toString(httpResponse.getEntity())`, already on the
classpath via `httpclient:4.5.14`, and assert the real body comes through). Don't write an assertion
that silently assumes the bug is already fixed.

## Testing `LoginController.hello()` end-to-end

Given the constructor constraints above, a controller-level test has to: set `IAM_MODE` +
`IAM_CONFIG` (pointing at your stub's port) as system properties, *then* `new LoginController()`,
then call `.hello(...)` directly with servlet types it takes as parameters
(`HttpServletRequest`, `HttpServletResponse`, `org.springframework.ui.Model` — e.g. Spring's
`MockHttpServletRequest`/`MockHttpServletResponse`/`ExtendedModelMap`, or hand-rolled fakes, since
no mocking library is currently a dependency). Useful real branches to target in `hello()`
(`src/main/java/net/whydah/sso/web/LoginController.java`, lines 61–115):
- `userticket` query param present + `userToken.length() > 10` → model gets `USERTOKEN`,
  `LOGOUTURL`, `REALNAME` (via `XpathHelper.getRealName`), returns view name `"hello"`.
- `userticket` present but resolved token too short → falls through to the cookie branch, then to
  `REDIRECT_TO_LOGIN_SERVICE` if that also fails.
- No `userticket`, `RequestHelper.hasRightCookie(request)` true, resolved token too short →
  `RequestHelper.removeUserTokenCookie(...)` is called and the method returns
  `REDIRECT_TO_LOGIN_SERVICE` — worth asserting the cookie-removal side effect, not just the return
  value.
