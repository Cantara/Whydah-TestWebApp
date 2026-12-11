---
name: whydah-testwebapp-embedded-jetty-spring-mvc-wiring
description: Explains how ServerRunner boots an embedded Jetty server under the "/test" context, hands every request to a single Spring DispatcherServlet configured from mvc-config.xml, and resolves view names to FreeMarker .ftl templates under src/main/resources/webapp/sso/. Use this when adding a new @RequestMapping route, debugging why a template isn't found or renders blank, or changing the port/context path for Whydah-TestWebApp.
---

# Embedded Jetty + Spring MVC wiring in TestWebApp

This app has no `web.xml` and is not deployed as a WAR. It's a plain `main()` that stands up
Jetty in-process and attaches one Spring `DispatcherServlet` to it. Everything below is read
directly from `src/main/java/net/whydah/sso/web/ServerRunner.java`,
`src/main/resources/webapp/sso/mvc-config.xml`, and `LoginController.java`.

## Boot sequence (`ServerRunner.java`)

```java
PORT_NO = getPortNo(AppConfig.readProperties().getProperty("myuri"));   // static field, set in main()
ServerRunner serverRunner = new ServerRunner();                         // builds server+servlet in constructor
serverRunner.start();
serverRunner.join();
```

- `PORT_NO` is derived from the `myuri` property (e.g. `http://localhost:9990/test/` in
  `testwebapp.TEST.properties`) via `new URL(URI).getPort()`. If `myuri` is missing/unparseable,
  `getPortNo` logs a warning and falls back to `9990` — it does **not** read the separate `port=9990`
  property that also exists in the properties file (that property is unused by `ServerRunner`).
- `PORT_NO` is a `public static` field set as a side effect of calling `main()`. If you ever construct
  `ServerRunner` directly (tests, another entry point) without going through `main()` first, it keeps
  whatever value it last had (default `9990` from the field initializer) — `getPortNo` won't run again.
- The constructor is where all the wiring actually happens:
  ```java
  server = new Server(PORT_NO);
  ServletContextHandler context = new ServletContextHandler(server, "/test");   // context path is hardcoded "/test"
  DispatcherServlet dispatcherServlet = new DispatcherServlet();
  dispatcherServlet.setContextConfigLocation("classpath:webapp/sso/mvc-config.xml");
  context.addServlet(new ServletHolder(dispatcherServlet), "/*");
  ```
  One servlet, mapped to everything under `/test`. There's no separate Jetty "default" servlet
  registered anywhere in this class — `mvc-config.xml`'s `<mvc:default-servlet-handler
  default-servlet-name="org.springframework.web.servlet.resource.DefaultServletHttpRequestHandler"/>`
  names a fallback servlet that `ServerRunner` never actually registers in Jetty. This wasn't exercised
  while reading the code, so treat it as a known fragile spot rather than a confirmed bug: if an
  unmapped `/test/*` request ever needs to fall through to "the default servlet", there may be nothing
  there to catch it.
- **Changing the port**: edit `myuri` in whichever `testwebapp.<MODE>.properties` is active for
  `IAM_MODE` (`ApplicationMode.getApplicationMode()` reads env/system property `IAM_MODE`, defaults to
  `TEST`), not the sibling `port=` key — it's dead for this purpose.
- **Changing the context path**: it's the literal string `"/test"` in the `ServerRunner` constructor —
  there's no config property for it.

## Spring wiring (`mvc-config.xml`, loaded from `classpath:webapp/sso/mvc-config.xml`)

The file lives at `src/main/resources/webapp/sso/mvc-config.xml` — classpath-relative, so the path
string in `setContextConfigLocation` must stay in sync with wherever that file physically sits under
`src/main/resources`.

Four things it sets up:

1. `<context:component-scan base-package="net.whydah.sso.web"/>` + `<mvc:annotation-driven/>` — any
   `@Controller` class anywhere under `net.whydah.sso.web` (or a subpackage) is picked up automatically.
   Currently that's just `LoginController` (package `net.whydah.sso.web`, same package as the scan root).
2. `freemarkerConfig` bean (`FreeMarkerConfigurer`) — `templateLoaderPath = classpath:webapp/sso/`.
   Templates must live in `src/main/resources/webapp/sso/` (flat, same directory as `mvc-config.xml`
   itself) — a template dropped anywhere else on the classpath won't be found.
3. `viewResolver` bean (`FreeMarkerViewResolver`) — `suffix = .ftl`, **`cache = false`**. A controller
   method returning the `String` `"hello"` resolves to `webapp/sso/hello.ftl`. Because caching is off,
   editing a `.ftl` file takes effect on the next request with no rebuild/restart — only Java changes
   need a restart.
4. `<mvc:resources>` mappings for `/images/**`, `/favicon.ico`, `/css/**` — served from classpath
   `images/`/`css/` (under `src/main/resources/`) or the webapp root, independent of the FreeMarker path.

## Routing today (`LoginController.java`)

No class-level `@RequestMapping` — each method's path is the whole mapping, resolved under the
`/test` context:

| Method | `@RequestMapping` | Resolves to full URL |
|---|---|---|
| `hello(...)` | `/hello` | `http://localhost:9990/test/hello` |
| `logut(...)` (note: misspelled, not `logout`) | `/logout` | `http://localhost:9990/test/logout` |
| `logout(...)` | `/locallogout` | `http://localhost:9990/test/locallogout` |
| `action(...)` | `/action` | `http://localhost:9990/test/action` — matches `ServerRunner.TESTURL` |

`hello()` and `logout()`/`logut()` return plain view-name strings (`"hello"`, `"logout"`) resolved by
the FreeMarker chain above; the other branches of `hello()` return `"redirect:" + ...` strings
(Spring's `redirect:` prefix convention, built from `REDIRECT_TO_LOGIN_SERVICE` /
`REDIRECT_TO_LOGOUT_SERVICE`, which point at the *external* SSO login webapp, not a local view).

### A real template/model mismatch to learn from

`ModelHelper.GREETING = "greeting"` (singular) is the only key ever put into the model under that
name (`model.addAttribute(ModelHelper.GREETING, ...)` in both `hello()` and `action()`). But
`hello.ftl` line 7 reads `${greetings!}` — **plural**, a different variable that is never set. Because
of the trailing `!` (FreeMarker's "default to empty if missing" operator), this doesn't throw — it just
silently renders nothing where the greeting was supposed to go. `action.ftl` gets it right
(`${greeting!}`, singular, matches `ModelHelper.GREETING`). Lesson: `${var!}` suppresses the error that
would otherwise catch exactly this kind of typo, so when a `.ftl` renders a blank spot, check for a
name mismatch against the `ModelHelper` constant before assuming the controller forgot to set it.

## Adding a new route

1. Add a `@RequestMapping("/yourpath")` method to `LoginController` (or a new `@Controller` class
   anywhere under `net.whydah.sso.web.*` — the component-scan base package covers subpackages too),
   returning a `String` view name, e.g. `return "mypage";`. Use `Model model` + `model.addAttribute(...)`
   for data, with keys defined as constants in `ModelHelper` (add one if needed) rather than inline
   string literals, to avoid the kind of singular/plural drift above.
2. Create `src/main/resources/webapp/sso/mypage.ftl` — must sit flat in that directory
   (`templateLoaderPath`), and its filename (minus `.ftl`) must exactly match the returned view name.
3. Reference model attributes in the template as `${attrName}` (required — throws if absent) or
   `${attrName!}` / `${attrName!"default"}` (optional, silently empty/defaulted if absent — see above
   for the risk).
4. Rebuild/restart to pick up the new Java (`mvn clean install`, or `mvn exec:java` per the
   `exec-maven-plugin` config whose `mainClass` is `net.whydah.sso.web.ServerRunner`); the new route is
   then live at `http://localhost:<PORT_NO>/test/yourpath` (port from `myuri`, default `9990`).
5. If the route needs no HTML at all (pure redirect or action), skip steps 2–3 and return a
   `"redirect:..."` string instead, following the `REDIRECT_TO_LOGIN_SERVICE` pattern.
