---
name: whydah-testwebapp-implementation-examples-catalog
description: Catalogs the 5 platform snippets under ImplementationExamples/ (JavaScript, Django, SharePoint, Spring Security, Mobile/PhoneGap) — what each one demonstrates, which other system some of them actually came from, and that none of them are referenced by pom.xml, compiled, run, or tested by the Maven build. Use this when asked to find, read, update, or "fix" one of these examples, when deciding whether a change to them needs a build/test step, or when explaining why `mvn clean install` doesn't touch this directory.
---

# ImplementationExamples/ catalog

Five standalone, uncompiled reference snippets living at the repo root, sibling to
`src/`. They are **not** part of the running TestWebApp (`net.whydah.sso.web.*`,
built from `src/main/java`) — they're copy-paste reference material for teams
integrating Whydah SSO from other stacks. `pom.xml` has no `sourceDirectory`,
resource, or module entry pointing at `ImplementationExamples/`, so `mvn clean
install` never touches, compiles, or tests any of it — Maven's default source
roots (`src/main/java`, `src/main/resources`) don't reach outside `src/`.

README.md says it outright: "This repository is lagging behind the development
of the Whydah modules and should only be used as study material." Treat every
file below as possibly stale and definitely unverified against current Whydah
service APIs.

## The 5 examples

| Dir | Demonstrates | Notable state |
|---|---|---|
| `Javascript/auth.js` | Plain-JS SPA login: cookie-based session (`createCookie`/`readCookie`), ticket/token exchange via synchronous XHR to `tokenservice/logon` and `.../get_usertoken_by_userticket` | `getTokenIdFromAppToken` has a dead, commented-out real-XML-parse path with the comment `//THIS DOESNT WORK BECAUSE SERVICE DOESNT RETURN VALID XML`, replaced by fragile string-splitting on `'applicationtokenID>'` |
| `Django/middleware.py` | `WhydahMiddleware.process_request`/`process_view` as Django request middleware: pulls `userticket` from query params, exchanges it for an app token then a user token, maps Whydah roles (`ReadOnly`/`Employee`/`Manager`/`Administrator`) onto Django `User`/`Group` objects | Python 2 only (`urllib2`, `except ... as e` via comma syntax, `.has_key`-era idioms) — won't run under Python 3 as-is; `from localsettings import ...` imports a config module that does not exist anywhere in this repo |
| `SharePoint/` | ASP.NET WebPartPage (`Pages/Default.aspx`, `Pages/ClientWebPart.aspx`) + `Scripts/App.js` (jQuery + doT.js templating) doing a live JSONP search against `https://cv.altran.no/solr/test/select` and rendering CV/people cards | This is a CV/people-search widget (Altran ACS Search), not a generic Whydah login example — it shows SharePoint hosting a client app that talks to an unrelated external search index, with Whydah nowhere in these files directly |
| `spring-security/` | A `WebSecurityConfigurerAdapter`-based Spring Security integration: `WhydahEntryPoint` (`AuthenticationEntryPoint`) exchanges a `userticket` for an app token then a user token via `WhydahService`, builds a `WhydahAuthentication`, and hands it to `WhydahAuthenticationProvider` | `WhydahAuthenticationProvider.authenticate()` just returns the input `Authentication` unchanged (no real auth check) — demonstrates wiring, not a working provider. Default endpoints (`@Value` fallbacks in `WhydahService`) point at `test.quadim.ai`, default app name `"Quadim CV"`, app id `101` — this is lifted from the Quadim CV-search integration, not from TestWebApp's own app (`Whydah-TestWebApplication`, id `9099`, see `src/main/resources/testwebapp.TEST.properties`; the repo-root `testwebapp.TEST.properties` template and `testwebapp.TEST_LOCALHOST.properties` instead use id `99`/name `WhydahTestWebApplication` — see the `whydah-testwebapp-local-dev-stack-topology` skill for how the three files differ). `WhydahEntryPoint` also imports `ai.quadim.cv.api.web.CvController`, a class that isn't a dependency anywhere in this repo's `pom.xml` — this file cannot compile standalone in this project, confirming it's drop-in reference text, not buildable code |
| `mobile-phonegap/whydah-auth.js` | Cordova/PhoneGap app login using `ChildBrowser` to open the SSO login page, then exchanging `userticket`/`usertokenid` for a user token and caching it in `localStorage` (`mobilefirst_usertoken`, `mobilefirst_member_id`, `mobilefirst_myHost`) | Hardcoded dev endpoints `http://mobilefirst.no:9997` / `:9998` and a hardcoded `appSecret` in source; `logout()` has a bug — it calls `localStorage.removeItem(mobilefirst_member_id)` (bare identifier, not `'mobilefirst_member_id'` string), which actually removes whatever property that undeclared global happens to resolve to, not the intended key |

`spring-security/spring-security-whydah-readme.md` is the only prose doc in the
set — it has example `WebSecurityConfigurerAdapter` configs and the Maven
coordinates (`net.whydah.sso:Whydah-TypeLib`) a real Spring Boot integration
would need, none of which are wired into this repo's own `pom.xml`.

## The load-bearing caveat

**None of these 5 trees are compiled, run, or tested by this repo's build.**
Concretely:
- `pom.xml`'s only `<build>` source references are the default `src/main/java`
  / `src/main/resources` Maven conventions — nothing under `ImplementationExamples/`.
- There's no second Maven module, no `maven-antrun`/exec step, and no test
  pointed at any of these files.
- The `spring-security` example imports a class (`CvController` from a `quadim.ai`
  package) that has no corresponding dependency in `pom.xml`, so it can't even
  compile on its own as Java source, let alone as part of this build.
- `Django/middleware.py` imports a local module (`localsettings`) that doesn't
  exist in this repo at all.

So: if you're asked to "fix" or "update" one of these, there is no test suite,
compiler, or CI job in this repo that will catch a mistake — verify by reading
against current Whydah API docs/other Whydah repos, not by running anything
here. And if you're asked whether changing one of these affects the TestWebApp
build or deploy, the answer is no — they're documentation, copied beside the
real app, not inputs to it.
