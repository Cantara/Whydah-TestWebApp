---
name: whydah-testwebapp-raw-protocol-not-sdk
description: Clarifies that Whydah-TestWebApp does NOT depend on Whydah-Java-SDK — it hand-rolls the logon/token-fetch HTTP+XML calls itself in SSOHelper/XpathHelper. CLAUDE.md was corrected to state this too; this skill has the full detail CLAUDE.md only summarizes. Use this whenever asked to add Whydah SDK calls here, to "follow the SDK pattern" from another Whydah repo, or to explain why this app builds/parses token XML by hand instead of calling SDK model classes.
---

# TestWebApp talks raw Whydah protocol, not the SDK

`CLAUDE.md`'s "No SDK" section already states this correctly — there is no `Whydah-Java-SDK` dependency
here, and if you see an older copy or cached summary of this repo claiming `Whydah-Java-SDK` is a key
dependency, that claim is stale and wrong. `pom.xml` has zero `net.whydah` / SDK group-id dependency of
any kind — its full dependency list is
`org.apache.httpcomponents:httpclient`, `org.slf4j:log4j-over-slf4j`, Jersey (`jersey-container-servlet`,
`jersey-common`, `com.sun.jersey:jersey-client`, `jersey-spring4`, `jersey-mvc-freemarker`), Spring
(`spring-beans/context/aop/webmvc/web`), Jetty, Freemarker, Logback, and JUnit (test scope). Nothing
whydah-branded. If you're tempted to add an SDK call or "match the SDK pattern" from another Whydah repo
(e.g. Whydah-SecurityTokenService or an SDK-based client), there is no SDK here to match against — check
how this repo actually does it instead, below.

## What it does instead: builds and parses token XML by hand

All of the SSO protocol lives in `src/main/java/net/whydah/sso/web/util/SSOHelper.java` and
`XpathHelper.java`, driven from `LoginController.hello()`.

**Application logon** (`SSOHelper.logonApplication()`):
- Builds an `ApplicationCredential` (`src/main/java/net/whydah/sso/web/data/ApplicationCredential.java`)
  from three properties read via `AppConfig.readProperties()`: `applicationname`, `applicationid`,
  `applicationsecret`.
- `ApplicationCredential.toXML()` string-concatenates the XML by hand — no JAXB, no SDK model class:
  ```xml
  <applicationcredential>
      <params>
          <applicationName>...</applicationName>
          <applicationID>...</applicationID>
          <applicationSecret>...</applicationSecret>
      </params>
  </applicationcredential>
  ```
- POSTs that XML as a form parameter (key `RequestHelper.APPLICATIONCREDENTIAL = "applicationcredential"`)
  to `<tokenServiceUri>/logon` using Apache `HttpClient`/`DefaultHttpClient` (the `org.apache.httpcomponents`
  dependency, not Jersey's client — Jersey's `WebResource` is only used to build the target URI string,
  the actual POST goes through `DefaultHttpClient.execute()`).
- Returns the raw response body (an `applicationtoken` XML doc) as a `String` — note line 67/102/133 call
  `httpResponse.getEntity().getContent().toString()`, which is almost certainly a bug (it stringifies the
  `InputStream` object, not its content — don't copy this pattern, and don't assume the returned "XML" is
  actually the body).

**User token fetch** (`SSOHelper.getUserTokenByTicket` / `getUserTokenByTokenID`):
- Both pull the application-token-ID out of the previously-fetched XML via
  `XpathHelper.getAppTokenIdFromAppToken()`, which parses with
  `javax.xml.parsers.DocumentBuilder` + `javax.xml.xpath.XPath` against the literal expression
  `/applicationtoken/params/applicationtokenID[1]`.
- POST to `<tokenServiceUri>/user/<applicationTokenId>/get_usertoken_by_userticket` (or
  `.../get_usertoken_by_usertokenid`), again via raw `HttpPost` + `DefaultHttpClient`, with the app-token
  XML and ticket/token-id as form params (`RequestHelper.APPTOKEN`, `USERTICKET`, `USERTOKENID`).
- The resulting `usertoken` XML is read back out with more one-off XPath calls in `XpathHelper`:
  `getUserTokenId` (`/usertoken/@id`), `getLifespan` (`/usertoken/lifespan`), `getTimestamp`
  (`/usertoken/timestamp`), `getRealName` (`/usertoken/firstname` + `/usertoken/lastname`, concatenated).

## Why this matters

If you're porting a fix from, or comparing behavior against, a repo that *does* use `Whydah-Java-SDK`
(e.g. SDK-based model classes for `ApplicationToken`/`UserToken`), the method names, XML shapes and
field names here are **not** the SDK's — they are this repo's own ad-hoc strings and XPath expressions.
Don't assume SDK classes like `ApplicationToken`/`UserToken` exist anywhere in this codebase (they don't
— `grep -r whydah.*sdk pom.xml` and `grep -rl "import net.whydah.sso.commands\|import net.whydah.sdk"
src/` both come back empty). Treat `SSOHelper` + `XpathHelper` as the entire client-side protocol
implementation — and if you ever encounter a stale summary of this repo (an old cached doc, an outdated
README mirror, etc.) claiming `Whydah-Java-SDK` is a dependency here, treat that claim as wrong, not
this repo's current `CLAUDE.md`.
