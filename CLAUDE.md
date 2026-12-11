# Whydah-TestWebApp

## Purpose
Reference/demo web application for the Whydah SSO platform. Requires a Whydah login to
reach its one real page, and bundles `ImplementationExamples/` — snippets showing how other
stacks (JavaScript, Django, SharePoint, Spring Security, Mobile/PhoneGap) might integrate
with Whydah. None of those examples are built, run, or tested by this repo's Maven build.

## Status: study material, not a current best-practice reference
Per this repo's own `README.md`: **"This repository is lagging behind the development of
the Whydah modules and should only be used as study material until we have time to update
the examples and codebase."** Treat patterns here as historical, not as the recommended way
to integrate with Whydah today.

## Tech stack
- **Java 21** (`pom.xml`: `maven.compiler.release` / `java.version` = 21) — not Java 8+.
- Build: Maven, packaged as a fat jar via `maven-shade-plugin`; `exec-maven-plugin` can also
  run `ServerRunner` straight from source.
- Runtime: embedded Jetty, Spring MVC (`DispatcherServlet` + `mvc-config.xml`), FreeMarker
  views under `src/main/resources/webapp/sso/`.

## No SDK — this is a hand-rolled SSO client
There is **no `Whydah-Java-SDK` (or any `net.whydah` / Whydah-branded) dependency** in
`pom.xml`. All SSO protocol handling is hand-rolled HTTP + XML in
`src/main/java/net/whydah/sso/web/util/SSOHelper.java` and `XpathHelper.java`: XML is built
by string concatenation, sent via Apache `HttpClient`, and parsed back out with one-off
`javax.xml.xpath` expressions. If you're comparing this code against an SDK-based Whydah
client, or tempted to "match the SDK pattern" from another Whydah repo, there is no SDK here
to match — the method names, XML shapes, and field names are this repo's own. See the
`whydah-testwebapp-raw-protocol-not-sdk` skill for the full dependency list and detail.

## Known bug — do not copy this pattern
All three `SSOHelper` HTTP calls (`logonApplication`, `getUserTokenByTicket`,
`getUserTokenByTokenID`) read the response body with `httpResponse.getEntity().getContent().toString()`
— this calls `Object.toString()` on an `InputStream`, not reading it, so the "XML" returned
is always garbage like `EofSensorInputStream@...`. This fails silently (downstream XPath
parsing just logs and returns `""`) rather than throwing. If you ever touch this code, the
fix is `EntityUtils.toString(httpResponse.getEntity())` (already on the classpath) — but
**do not use this file as a reference for how to read an HTTP response correctly**. See the
`whydah-testwebapp-sso-handshake-and-response-bug` skill for the full handshake and a second,
related bug (the POST body is never actually attached to the request either).

## The existing test suite does not validate anything
`CookieTest` and `EnvironmentTest` are the only tests, and neither can ever fail — they don't
exercise `LoginController`, `SSOHelper`, or `XpathHelper` against real or stubbed behavior.
A green build here is not evidence the login flow works. See the
`whydah-testwebapp-adding-real-tests` skill before adding tests or trusting CI "passing" as
a signal.

## Local dev stack topology
TestWebApp (port parsed out of `myuri`, default **9990**, context `/test`) cannot complete a
login alone. Its properties files also point at:
- **9997** — `logonservice` → **SSOLoginWebApp** (the login UI the browser is redirected to;
  TestWebApp's own code never calls it directly).
- **9998** — `tokenservice` → **SecurityTokenService (STS)** (the only host `SSOHelper`
  actually makes HTTP calls to).
- Transitively, **UserIdentityBackend** reachable from STS, unless STS is run in DEV mode
  with file-based dummy tokens.

`IAM_MODE` (`TEST` / `TEST_LOCALHOST`) only changes which application credentials are sent —
both bundled files point at identical `localhost` URLs. To point at a non-localhost Whydah
environment you must supply an `IAM_CONFIG` override file. See the
`whydah-testwebapp-local-dev-stack-topology` skill for the full picture, including a `port=`
property in the bundled files that looks load-bearing but is never read.

## knowledge.yaml / llms.txt — do not trust either blindly
`llms.txt` and the root `knowledge.yaml` **disagree** about where this repo's KCP manifest
lives: `llms.txt` still points agents at an older wiki-hosted `v0.14` manifest, while
`knowledge.yaml` is `v0.26` and self-declares as authoritative via its own `serving.manifest`
block. On top of that, `knowledge.yaml`'s own `version:` and `updated:` metadata fields have
drifted from `pom.xml` and git history and are not reliably bumped when the manifest is
edited — a valid `knowledge.yaml.sig` only proves the YAML text matches what CI last signed,
not that it still matches the code. Don't resolve this conflict unilaterally (editing one
file to match the other) — surface it and let a human pick the direction. Run the drift
check in the `whydah-testwebapp-kcp-manifest-drift-check` skill before citing or
programmatically consuming either file.

## Skills
This repo has repo-local skills under `.claude/skills/` (12 topic-specific skills covering
config modes, the embedded Jetty/Spring wiring, cookie/session handling, build & legacy
deploy, the login decision logic in `LoginController.hello()`, the XPath/token field
reference, and the topics called out above) — see that directory for the full list rather
than duplicating every description here.

For broader Whydah/Cantara ecosystem context that isn't specific to this repo, see the
`cantara-whydah`, `whydah-sts-development`, `whydah-sdk-development`, and
`whydah-support-services` skills.

## Key entry points
- `http://localhost:9990/test/hello` — triggers the login flow.
- `ImplementationExamples/` — platform-specific integration snippets (not built/tested).
- `pom.xml` — Maven coordinates `net.whydah.sso.web:TestWebApp`.

## Development
```bash
# Build
mvn clean install

# Run (needs SSOLoginWebApp on 9997 and STS on 9998 reachable — see above)
java -jar target/TestWebApp-*.jar
```
