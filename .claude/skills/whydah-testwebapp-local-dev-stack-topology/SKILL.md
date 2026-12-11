---
name: whydah-testwebapp-local-dev-stack-topology
description: Explains what else must be running for Whydah-TestWebApp to actually complete a login — the SSOLoginWebApp login UI and SecurityTokenService (STS), on the ports TestWebApp's own properties files point at — and how to repoint it from the bundled localhost config to a local or shared Whydah environment. Use this whenever TestWebApp fails to log in, hangs on redirect, throws on startup over missing properties, or someone asks how to run/wire up TestWebApp end-to-end.
---

# TestWebApp's local dev stack topology

TestWebApp (this repo) is a thin reference client. By itself it cannot complete a login —
it needs two other Whydah services reachable at the URLs in its own properties file, and
(transitively, for a *real* login) the identity store behind one of them.

## What TestWebApp itself resolves at startup

Three properties, read by `AppConfig.readProperties()` and consumed in
`LoginController`'s constructor (`src/main/java/net/whydah/sso/web/LoginController.java`) —
if any of the three is `null` the constructor logs an error and calls `System.exit(1)`:

| Property | Bundled value (TEST & TEST_LOCALHOST) | Who it points at | How TestWebApp uses it |
|---|---|---|---|
| `myuri` | `http://localhost:9990/test/` | itself | `ServerRunner.getPortNo()` parses the port out of **this** URL to bind Jetty — see gotcha below |
| `logonservice` | `http://localhost:9997/sso/` | **SSOLoginWebApp** (login UI) | browser is `redirect:`ed here — `.../login?redirectURI=...` and `.../logout?redirectURI=...` built in `LoginController`'s ctor |
| `tokenservice` | `http://localhost:9998/tokenservice/` | **SecurityTokenService (STS)** | passed straight into `new SSOHelper(tokenServiceUri)` — all direct server-to-server HTTP (`logonApplication()`, `getUserTokenByTicket()`, `getUserTokenByTokenID()`) goes here |

So concretely: **port 9997 is SSOLoginWebApp, not STS** — `logonservice` is only ever used to
build browser-redirect URLs (`REDIRECT_TO_LOGIN_SERVICE`, `REDIRECT_TO_LOGOUT_SERVICE`,
`LOGOUT_SERVICE`), TestWebApp's own Java code never calls it directly. **Port 9998 (`tokenservice`)
is STS**, and is the only remote host `SSOHelper` actually makes HTTP calls to.

TestWebApp never talks to UserIdentityBackend (UIB) directly — there's no UIB URL anywhere in
its properties files. But STS validates real user credentials against UIB, so for an actual
username/password login to succeed (as opposed to STS running in DEV mode with
file-based dummy tokens), UIB has to be up and reachable from STS too. If you only bring up
SSOLoginWebApp + STS and STS isn't in DEV mode, login will fail at the credential-check step
inside STS, not inside TestWebApp.

## Minimum stack to exercise `/test/hello` end-to-end

1. **TestWebApp** itself — `ServerRunner` binds Jetty on the port parsed from `myuri`
   (9990 by default) under context path `/test` (`new ServletContextHandler(server, "/test")`),
   dispatching through `mvc-config.xml`. Hit `http://localhost:9990/test/hello`.
2. **SSOLoginWebApp** on port 9997 — handles the actual login form; TestWebApp only redirects
   the browser here and expects it to redirect back to `myuri + "hello"` with a `userticket`
   query param.
3. **SecurityTokenService** on port 9998 — issues the ApplicationToken (`SSOHelper.logonApplication()`)
   and resolves the UserToken from that ticket (`SSOHelper.getUserTokenByTicket()`).
4. **UserIdentityBackend**, reachable from STS — only needed if STS is doing real credential
   checks. If you just want to see the "hello" page render without a real identity, run STS in
   DEV mode instead (file-based `t_<username>.token` tokens — see the `whydah-sts-development`
   skill) and skip standing up UIB.

Without (2) and (3) actually listening, `/test/hello` either hangs on the initial redirect
(nothing listening on 9997) or `SSOHelper`'s `DefaultHttpClient.execute()` call throws a
connection-refused exception out of `logonApplication()` (nothing on 9998) — there's no
graceful degradation anywhere in `LoginController`/`SSOHelper` for a dead downstream.

## Picking which Whydah environment to point at

Two independent knobs, both read in `AppConfig.readProperties()`:

- **`IAM_MODE`** (env var, checked first, then system property — `ApplicationMode.getApplicationMode()`)
  selects *which bundled classpath file* to load: `TEST` → `testwebapp.TEST.properties`,
  `TEST_LOCALHOST` → `testwebapp.TEST_LOCALHOST.properties` (both under `src/main/resources/`).
  Anything else, or unset-and-missing (it silently defaults to `TEST` if truly unset — the
  commented-out `System.exit(4)` in `ApplicationMode` is dead code), and a value outside those
  two literally calls `System.exit(5)`.
- **`IAM_CONFIG`** (system property only, `AppConfig.IAM_CONFIG_KEY`) names an *external* file
  path. If set, its properties are loaded **on top of** the classpath ones (`loadFromFile` calls
  `properties.load()` again into the same `Properties` object), so it only needs to contain the
  keys you want to override. If the path is set but doesn't exist, that's also `System.exit(3)`.

**Gotcha: `TEST_LOCALHOST` is not actually a "local" config.** Diffing the two bundled files,
every URL (`myuri`, `logonservice`, `tokenservice`) is byte-for-byte identical —
`http://localhost:...` in both. The only difference is `applicationid`/`applicationname`
(9099/`Whydah-TestWebApplication` for `TEST` vs 99/`WhydahTestWebApplication` for
`TEST_LOCALHOST`). Switching `IAM_MODE` between the two changes nothing about which host you
talk to — it only changes which application credentials get sent to STS.

To point TestWebApp at a **shared** (non-localhost) Whydah environment, you must supply your
own file via `IAM_CONFIG`, since neither bundled classpath file differs on host — e.g.:

```properties
# my-shared-env.properties — only the keys that differ from the bundled defaults
logonservice=https://sso.shared-env.example.com/sso/
tokenservice=https://sso.shared-env.example.com/tokenservice/
```

```bash
java -DIAM_MODE=TEST -DIAM_CONFIG=/path/to/my-shared-env.properties -jar target/TestWebApp-*.jar
```

This is exactly the pattern `scripts/start-service.sh` ships (pointed at
`/home/TestWebApp/testwebapp.TEST.properties` — i.e. an external copy of the same localhost
file, which is why that script also only makes sense with a real local/dev stack behind it).

## A property that looks load-bearing but isn't

Both properties files also define `port=9990` and `standalone=false`. Neither is read anywhere
in `src/main/java/` (confirmed: no `getProperty("port")` or `getProperty("standalone")` call
exists in the codebase) — `port` is dead weight left over from whatever generated the template
in the README, and the actual bind port always comes from parsing `myuri`
(`ServerRunner.getPortNo(AppConfig.readProperties().getProperty("myuri"))`, falling back to
9990 only if that URL fails to parse). If you need TestWebApp on a different port, change the
port number inside `myuri`, not `port`.
