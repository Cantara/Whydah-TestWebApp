---
name: whydah-testwebapp-config-modes-and-overrides
description: Explains how Whydah-TestWebApp picks its properties file at boot via ApplicationMode/AppConfig — only TEST and TEST_LOCALHOST are real modes (a stale comment claims PROD exists; it doesn't), and a second file named by the -DIAM_CONFIG system property can override the classpath defaults. Use this whenever adding a new deploy mode, setting/debugging IAM_MODE or IAM_CONFIG, tracing why a property value isn't taking effect, or explaining this app's config loading to someone touching ApplicationMode.java/AppConfig.java.
---

# TestWebApp config: modes and the IAM_CONFIG override

Two classes own all config loading, both in `src/main/java/net/whydah/sso/config/`:
`ApplicationMode.java` picks a *mode name*, `AppConfig.java` turns that mode name into a
`Properties` object.

## ApplicationMode: only TEST and TEST_LOCALHOST exist

`ApplicationMode.getApplicationMode()`:
1. Reads env var `IAM_MODE`, falling back to system property `IAM_MODE`.
2. If neither is set, **silently defaults to `TEST`** — the `exit(4)` path for "not defined" is
   dead code, commented out (lines 26-27).
3. Validates the result against `Arrays.asList(TEST, TEST_L)` i.e. `"TEST"` / `"TEST_LOCALHOST"`
   only. Anything else (including `"PROD"` or `"DEV"`) hits `System.err.println(...)` +
   `System.exit(5)`.

**The comment on line 19, `// Enten PROD, TEST, DEV` (Norwegian: "Either PROD, TEST, DEV"), is
stale and wrong.** There is no PROD or DEV mode in this app — only `TEST` and `TEST_LOCALHOST`
pass the `Arrays.asList(...)` check. Don't trust that comment, and don't "fix" the
`System.exit(5)` branch into a no-op to make PROD work — if PROD-like behavior is wanted, add it
properly as a third literal in `Arrays.asList(TEST, TEST_L)` plus a corresponding properties file.
Despite the mode name, this app is deployed as a real running service with `IAM_MODE=TEST` — see
`README.md`'s `start-service.sh` example — "TEST" here is just the mode label, not an indication
the deployment itself is non-production.

## AppConfig: two-layer property loading

`AppConfig.readProperties()`:
1. `loadFromClasspath(appMode)` — builds the filename `"testwebapp.%s.properties".formatted(appMode)`
   and loads it via `AppConfig.class.getClassLoader().getResourceAsStream(...)`. The two files that
   ship in `src/main/resources/` are `testwebapp.TEST.properties` and
   `testwebapp.TEST_LOCALHOST.properties` — matching the two valid modes exactly. If the resource
   is missing, it logs an error and calls `System.exit(3)`.
2. If system property `IAM_CONFIG` (constant `AppConfig.IAM_CONFIG_KEY`) is set, `loadFromFile()`
   loads that file **on top of** the classpath properties — `Properties.load()` on an
   already-populated `Properties` object, so file values overwrite classpath keys with the same
   name but anything the file doesn't mention still comes from the classpath copy. If the file is
   set but doesn't exist on disk, same thing: logged error + `System.exit(3)`.

So there's no single "merged config" file to go look at — the effective config is always
classpath-defaults-then-optional-file-override, computed fresh on every `readProperties()` call
(it's not cached — `LoginController`, `ServerRunner`, and `SSOHelper` each call
`AppConfig.readProperties()` independently and re-read/re-merge both layers every time).

**Gotcha: `System.exit(3)` is reused for two different failures** — a missing classpath resource
and a missing `-DIAM_CONFIG` file both exit(3). If the process dies with exit code 3, check the
log line text (`"Error reading {} from classpath"` vs `"Config file {} ... not found"`) to tell
which layer failed, not just the exit code.

## Wiring it up at runtime

Real example from `README.md` / `scripts/start-service.sh`:
```sh
java -DIAM_MODE=TEST -DIAM_CONFIG=/home/TestWebApp/testwebapp.TEST.properties -jar TestWebApp.jar
```
Note both are set via `-D` (system properties), not env vars, even though `ApplicationMode` checks
env first. Also note the override file path here has the *same basename* as the classpath
resource it's overriding — that's a convention in this example, not a requirement; `IAM_CONFIG`
accepts any path.

There's also a bare `testwebapp.TEST.properties` checked in at the **repo root** (not under
`src/main/resources/`) — that one isn't on the classpath and isn't loaded by any code path; treat
it as a sample/reference file for the `-DIAM_CONFIG` override, not a third config source.

## Keys that are loaded but never read back

Both shipped properties files define `standalone` and `port` (e.g. `standalone=false`, `port=9990`
in `testwebapp.TEST.properties`). Neither key is ever read via `config.getProperty(...)` anywhere
under `src/main/java` — `ServerRunner` derives its actual port from parsing the `myuri` property's
URL (`new URL(URI).getPort()`), not from `port`. Don't assume changing `port=` or `standalone=` in
a properties file changes anything; trace the six keys that *are* actually consumed
(`applicationname`, `applicationid`, `applicationsecret` in `SSOHelper`; `myuri`, `logonservice`,
`tokenservice` in `LoginController`/`ServerRunner`) before assuming a property is dead or live.
