---
name: whydah-testwebapp-kcp-manifest-drift-check
description: Explains how to check whether this repo's root knowledge.yaml (KCP manifest) is actually trustworthy — comparing its version/updated fields against pom.xml and git log — and flags that llms.txt currently points agents at a different, older wiki-hosted v0.14 manifest instead of the signed root v0.26 one. Use this before citing, indexing, or programmatically consuming Whydah-TestWebApp's knowledge.yaml or llms.txt, and before editing either file to "fix" the KCP setup here.
---

# Whydah-TestWebApp: is the KCP manifest trustworthy?

This repo has **two files claiming to tell an agent where its KCP manifest lives, and they
disagree** — on version, on URL, and on which one is authoritative. Neither the ed25519
signature nor the presence of a `serving` block proves the content is current. Check before
trusting either.

## The two conflicting pointers

- **`llms.txt`** (root, added `b16b440` 2026-05-07) tells agents:
  > "KCP v0.14 manifest for this repository (wiki-hosted):
  > `https://wiki.cantara.no/knowledge/repos/Whydah-TestWebApp.yaml`"
- **`knowledge.yaml`** (root) declares `kcp_version: "0.26"` and, since commit `728eb3c`
  (2026-07-14, "KCP 0.26 — repair manifest YAML, add serving endpoint binding"), carries its
  own `serving.manifest` field (KCP SPEC v0.26 §3.12) naming *itself* —
  `https://raw.githubusercontent.com/Cantara/Whydah-TestWebApp/master/knowledge.yaml` — as the
  authoritative manifest URL.

`llms.txt` was never touched after `knowledge.yaml` was upgraded from v0.14 → v0.21
(`0c26adb`, 2026-06-20) → v0.26 (`728eb3c`, 2026-07-14). So right now: two manifests, two
version numbers twelve minors apart, two URLs, and the newer one explicitly claims to be the
one agents should use via its own `serving` block — while `llms.txt` (the file agents are
likely to read *first*, per its own "Structured Navigation for AI agents" heading) still sends
them to the older wiki copy.

## The root manifest's own fields don't agree with reality either

`knowledge.yaml` top-of-file metadata:
```yaml
kcp_version: "0.26"
updated: "2026-06-20"
...
version: 2.30.0-SNAPSHOT   # (the unit's `version:` field, line 17)
```

- `pom.xml` currently declares `<version>2.31.5-SNAPSHOT</version>`. The manifest's
  `version: 2.30.0-SNAPSHOT` has been wrong since the file was *first created*
  (`7b7fbd8`, 2026-03-10) — it has never once been bumped across three
  `maven-release-plugin` releases since (`TestWebApp-2.31.2` 2025-11-14, `-2.31.3`
  2025-12-18, `-2.31.4` 2026-07-14).
- The `updated: "2026-06-20"` field is also stale relative to the file's own history: the
  last real edit to `knowledge.yaml` was `728eb3c` on **2026-07-14**, but that commit didn't
  bump `updated` either — it's still carrying the date from the *previous* edit
  (`0c26adb`/`520bcab`, 2026-06-20).

## Why the signature doesn't help you here

`.github/workflows/sign-kcp.yml` triggers only on:
```yaml
on:
  push:
    branches: [main, master]
    paths: [knowledge.yaml]
```
A valid `knowledge.yaml.sig` only proves the YAML *text* matches what was last signed — it
says nothing about whether that text still matches the code. Dependency/version churn in
`pom.xml` never touches `knowledge.yaml`, so it never re-triggers signing. Concretely: two
commits after the manifest was last edited — `7657dcb`/`0ff9e6e` (2026-07-17, major
jetty-server + spring-beans bumps) and `4867ac9` (2026-09-11, reverting those same bumps) —
changed `pom.xml` significantly and the signed manifest noticed none of it.

## Quick drift-check procedure

```bash
# 1. Manifest's claimed version vs actual build version
grep '^version:' knowledge.yaml
grep -m1 '<version>' pom.xml

# 2. Manifest's claimed update date vs its real last edit
grep '^updated:' knowledge.yaml
git log -1 --format='%ad' --date=short -- knowledge.yaml

# 3. What's changed since the manifest was last touched (a signed manifest can't see this)
git log --oneline "$(git log -1 --format=%H -- knowledge.yaml)"..HEAD

# 4. Cross-check llms.txt against the root manifest
grep -i 'kcp\|knowledge' llms.txt
grep -E 'kcp_version|serving:' -A2 knowledge.yaml
```

If (1) or (2) shows a mismatch, or (3) returns commits, treat `knowledge.yaml`'s metadata
fields (not necessarily its `units:` content) as unverified for anything time-sensitive. If
(4) shows `llms.txt` still naming a different version/URL than `knowledge.yaml`'s own
`serving` block, that's the two-manifest conflict above, not a new regression — but still
worth flagging if it shows up unresolved in a future PR.

## What not to do about it

Don't silently "fix" this by editing one file to match the other. The root `knowledge.yaml`
is newer, signed, and self-declares authoritative via `serving.manifest` — but the wiki copy
`llms.txt` points to may be the org's intended cross-repo source of truth for reasons outside
this repo (Cantara's wiki hosts manifests for many repos; this one might be a holdover from
before per-repo root manifests existed, or might be intentionally kept for a different
consumer). Surface the conflict and let a human pick the direction rather than assuming
the newer file wins.
