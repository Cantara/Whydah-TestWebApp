---
name: whydah-testwebapp-build-package-and-legacy-deploy
description: Explains how Whydah-TestWebApp's pom.xml turns into a runnable artifact — exec-maven-plugin for running ServerRunner straight from source, maven-shade-plugin for the fat jar `mvn clean install` produces — and how the legacy scripts/update-service.sh + scripts/start-service.sh pair pulls that jar from mvnrepo.cantara.no and symlinks/restarts it on a box. Use this when building or running the jar from this repo, debugging why `mvn exec:java` or the packaged jar won't start, or touching/deploying via scripts/update-service.sh or scripts/start-service.sh.
---

# TestWebApp: build, packaging, and legacy service deploy

Build/packaging/ops concern only. For which services need to be running locally (STS, UIB, etc.) see
`whydah-sts-development` / `cantara-whydah`; for SDK usage see `whydah-sdk-development`; for
support/runbook concerns see `whydah-support-services`. None of those cover the plugin wiring or the
`scripts/*.sh` deploy pattern below — this is the only place that ground is documented.

## Two ways to run it from source

`pom.xml` wires the same entry point, `net.whydah.sso.web.ServerRunner` (`ServerRunner.main`,
`src/main/java/net/whydah/sso/web/ServerRunner.java`), two different ways:

1. **exec-maven-plugin** (pom.xml:179-193), `mainClass` = `net.whydah.sso.web.ServerRunner`, goal `java`,
   with **no `<phase>` element** on the execution. Don't assume `mvn clean install` triggers it — an
   execution with only a `<goal>` and no `<phase>` relies on whatever default-phase binding
   `exec-maven-plugin:3.1.0`'s `java` mojo declares, which isn't visible from this file. The reliable way
   to run straight from source is to invoke the goal explicitly: `mvn compile exec:java` (or
   `mvn exec:java` if classes are already compiled).
2. **The packaged jar** — see below. This is what the legacy deploy scripts and `CLAUDE.md`'s
   `java -jar target/TestWebApp-*.jar` actually use.

## Packaging: `mvn clean install` produces one fat jar, not a jar + separate deps

- `maven-jar-plugin` (pom.xml:194-209) sets `Main-Class: net.whydah.sso.web.ServerRunner` in the manifest.
- `maven-shade-plugin:3.4.1` (pom.xml:210-239) is bound to the `package` phase explicitly, goal `shade`.
  By shade's default behavior this **replaces** `target/TestWebApp-<version>.jar` in place with the
  shaded uber-jar and stashes the thin original at `target/original-TestWebApp-<version>.jar` — so the
  single glob in `CLAUDE.md` (`java -jar target/TestWebApp-*.jar`) is correct, but if you ever need the
  *un-shaded* jar for some reason, it's the `original-` one, not the plain-named one.
- The shade config excludes `junit:junit` from the merged artifact set, and adds three resource
  transformers: `ServicesResourceTransformer`, `ComponentsXmlResourceTransformer`, and two
  `AppendingTransformer`s for `META-INF/spring.handlers` and `META-INF/spring.schemas`. Those last two
  matter specifically because Spring's XML namespace handler/schema lookup files are one-per-jar on the
  classpath; without `AppendingTransformer` merging them, shading would let one dependency's
  `spring.handlers`/`spring.schemas` silently clobber another's and break Spring XML context loading
  (`DispatcherServlet` loads `classpath:webapp/sso/mvc-config.xml` via Spring MVC — this is why the
  transformers exist, not boilerplate).
- Current version is `2.31.5-SNAPSHOT` (pom.xml:5), so a local build produces
  `target/TestWebApp-2.31.5-SNAPSHOT.jar`. The parent is `no.cantara.emi:parent:8` — plugin/version
  defaults not visible in this pom may come from there; don't assume this pom.xml is the whole picture
  for `mvn deploy` targets (only `cantara-releases` is declared under `<repositories>`, pom.xml:254-261;
  the snapshots repo used by `update-service.sh` isn't declared here).

## Runtime config: `IAM_MODE` + `IAM_CONFIG`, two different property files

`ServerRunner.main` calls `AppConfig.readProperties()` (`src/main/java/net/whydah/sso/config/AppConfig.java`):

1. `ApplicationMode.getApplicationMode()` reads env var `IAM_MODE`, falling back to system property
   `IAM_MODE`, falling back to `"TEST"` **silently** — the old hard-fail (`System.exit(4)` if unset) is
   commented out in `ApplicationMode.java:26-27`. Only `"TEST"` or `"TEST_LOCALHOST"` are valid; anything
   else calls `System.exit(5)`.
2. It loads `testwebapp.<MODE>.properties` **from the classpath** (`AppConfig.java:30-41`) — i.e. from
   inside the jar, from `src/main/resources/testwebapp.TEST.properties` or
   `testwebapp.TEST_LOCALHOST.properties`. Missing resource → `System.exit(3)`.
3. If system property `IAM_CONFIG` is set, it then loads that **external file path** and overlays its
   values on top (`AppConfig.java:43-52`). Missing file at that path → also `System.exit(3)`, with no
   stack trace, just a logged error — the process just dies.

**Gotcha:** there are *three* `testwebapp.TEST.properties` files in this repo and they don't agree:
`src/main/resources/testwebapp.TEST.properties` (`applicationid=9099`, name
`Whydah-TestWebApplication`), `src/main/resources/testwebapp.TEST_LOCALHOST.properties`
(`applicationid=99`, name `WhydahTestWebApplication`, no `port=` line), and the repo-root
`testwebapp.TEST.properties` (`applicationid=99`, name `WhydahTestWebApplication`) which is a template
for the file that gets hand-copied to `/home/TestWebApp/testwebapp.TEST.properties` on a legacy box.
Editing the one bundled in `src/main/resources` has **no effect** on a box already running the jar with
`-DIAM_CONFIG=/home/TestWebApp/testwebapp.TEST.properties` — that box reads whatever was manually placed
at that external path, not what's baked into the jar.

`ServerRunner.PORT_NO` (`ServerRunner.java:16-22`) is derived by parsing the port out of the `myuri`
property (`new URL(myuri).getPort()`), not from the separate `port=` key some of the properties files
also set — `port=9990` in `testwebapp.TEST.properties` is effectively unused for binding; it's `myuri`'s
`:9990` that controls what Jetty binds to.

## Legacy deploy: `scripts/update-service.sh` + `scripts/start-service.sh`

These are real, committed scripts (not just the versions quoted in `README.md`, which differ slightly —
but only for `update-service.sh`: the README's copy uses `#!/bin/sh` and plain `http://`, while the real
`scripts/update-service.sh` uses `#!/bin/bash` and `https://`. `start-service.sh` has **no such drift** —
both the README's copy and the real `scripts/start-service.sh` are identical one-liners starting
`#!/bin/sh`, with no `https://` in either since that script never fetches anything over HTTP itself).

**`scripts/update-service.sh`** — hardcodes `A=TestWebApp` and `V=SNAPSHOT` (the `else` branch for a
pinned release version is dead code as checked in; `V` is never anything but `"SNAPSHOT"` here). For the
SNAPSHOT path it:
1. Fetches `https://mvnrepo.cantara.no/.../net/whydah/sso/web/TestWebApp/maven-metadata.xml`, greps every
   `<version>` tag and takes the **last** match (`tail -n 1`) as the latest SNAPSHOT version string. This
   is fragile: `maven-metadata.xml` can contain more than one `<version>` element (top-level plus
   `<versions><version>` entries), so this depends on the last one in file order being the right one —
   it isn't a real XML parse.
2. Fetches that version's own `maven-metadata.xml`, greps `<value>` and takes the **first** match
   (`head -1`) as the snapshot build timestamp+buildnumber, to build
   `JARFILE="TestWebApp-$build.jar"` (e.g. `TestWebApp-2.31.5-20261210.093000-7.jar` — a timestamped
   name, not the plain `-SNAPSHOT.jar` you get from a local `mvn package`).
3. `wget -O $JARFILE -q -N $url` — `-N` means it only re-downloads if the remote is newer, so re-running
   this script is a no-op if nothing changed upstream.
4. Replaces the `TestWebApp.jar` symlink (`unlink` + `ln -s`) to point at the freshly downloaded
   timestamped jar.

**`scripts/start-service.sh`** is one line:
```sh
nohup /usr/bin/java -DIAM_MODE=TEST -DIAM_CONFIG=/home/TestWebApp/testwebapp.TEST.properties -jar /home/TestWebApp/TestWebApp.jar
```
Note there is **no trailing `&`** in the committed script — as checked in, running it with `sh
start-service.sh` directly blocks the calling shell; whatever drives it in practice must be backgrounding
the call itself (or piping/redirecting elsewhere), since the script alone doesn't daemonize. There's also
no PID file and no explicit log redirect, so stdout/stderr fall through to `nohup`'s default
`nohup.out` in the current directory — the app's own logging is separately configured via
`src/main/resources/logback.xml`, so `nohup.out` is not where to look for application logs.

Together, the update→start cycle on a legacy box is: `update-service.sh` repoints the `TestWebApp.jar`
symlink at a new timestamped jar pulled from mvnrepo.cantara.no, then `start-service.sh` runs whatever
that symlink currently points at, against whatever `testwebapp.TEST.properties` happens to be sitting at
`/home/TestWebApp/` — neither script touches the other's config surface, so a stale symlink or a stale
properties file are two independent ways this can silently run the wrong thing.
