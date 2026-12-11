---
name: whydah-testwebapp-xpath-token-field-reference
description: Maps every field XpathHelper.java reads (and the richer fields it doesn't) against the real usertoken/applicationtoken XML shapes captured in the dev_*.ftl fixtures, since those XPath expressions and fixtures are the only documentation of this app's expected token schema. Use this when adding a new field extraction from userToken/appToken XML, debugging why a field comes back empty, or figuring out what a usertoken/applicationtoken XML actually looks like here.
---

# usertoken / applicationtoken XML field reference

`src/main/java/net/whydah/sso/web/util/XpathHelper.java` has no schema doc, no XSD, no SDK model class
backing it (see `whydah-testwebapp-raw-protocol-not-sdk`). The only places that show the *shape* of the
XML it parses are its own XPath literals, plus two static fixture templates that were clearly built from
a real server response:

- `src/main/resources/webapp/sso/dev_usertoken.1.ftl`
- `src/main/resources/webapp/sso/dev_applicationtoken.1.ftl`

Read those two files first when you need to know what a field actually looks like — they're sample XML,
not Freetemplate markup (no `${...}` interpolation in either).

## usertoken XML — what's read vs. what's there

`dev_usertoken.1.ftl` sample root:

```xml
<usertoken id="a96a517f-cef3-4be7-92f5-f059b65e4071">
    <uid></uid>
    <timestamp></timestamp>
    <lifespan>3600000</lifespan>
    <issuer>/token/issuer/tokenverifier</issuer>
    <securitylevel>0</securitylevel>
    <username></username>
    <firstname>Olav</firstname>
    <lastname>Nordmann</lastname>
    <email></email>
    <personRef></personRef>
    <application ID="2349785543">
        <applicationName>Whydah.net</applicationName>
        <organizationName>Kunde 3</organizationName>
        <role name="styremedlem" value=""/>
    </application>
    <application ID="appa">...</application>
    <ns2:link type="application/xml" href="/" rel="self"/>
    <hash type="MD5">8a37ef9624ed93db4873035b0de3d1ca</hash>
</usertoken>
```

`XpathHelper` only ever reads 4 of these fields:

| Method | XPath | Fixture value |
|---|---|---|
| `getUserTokenId` | `/usertoken/@id` | `a96a517f-cef3-4be7-92f5-f059b65e4071` |
| `getLifespan` | `/usertoken/lifespan` | `3600000` |
| `getTimestamp` | `/usertoken/timestamp` | `""` (empty in fixture) |
| `getRealName` | `/usertoken/firstname` + `/usertoken/lastname`, space-joined | `"Olav Nordmann"` |

**`getUserTokenId`, `getLifespan` and `getTimestamp` have no callers anywhere in `src/`** (verified by
grep across the whole tree, tests included) — they're dead extractors kept around, not wired into
`LoginController`. Only `getRealName` is actually called, 3 times, all in `LoginController.hello()`
(lines 74, 87, 106), feeding `ModelHelper.REALNAME` → `${realname}` in `hello.ftl`.

**`getRealName` returns `" "` (a single space), not `""`, when both names are blank** — it always does
`firstname + " " + lastname` with no null/empty guard, so a token with empty `firstname`/`lastname`
renders as a lone space in the greeting rather than an obviously-empty name. Don't assume a falsy check
on the result catches the "no name" case.

**Everything else in the fixture is unreachable by this app**: `uid`, `issuer`, `securitylevel`,
`username`, `email`, `personRef`, the `hash`, and — notably — the whole repeated `<application>` block
(per-app `ID` attribute, `applicationName`, `organizationName`, and `role name=/value=` pairs). If a task
needs org/role/privilege data for the logged-in user, it is present in the XML the app already has in
hand (`model.addAttribute(ModelHelper.USERTOKEN, userToken)` stores the *raw XML string*, dumped verbatim
into a `<TEXTAREA>` in `hello.ftl`) but there is currently no XPath helper that parses it out — you'd be
writing the first one, following the same `DocumentBuilder` + `XPathFactory` boilerplate as the existing
methods, not extending something that half-exists.

## applicationtoken XML — what's read vs. what's there

`dev_applicationtoken.1.ftl` sample:

```xml
<applicationtoken>
    <params>
        <applicationtokenID>378d519c14b8acf068c4d7f020240f7e</applicationtokenID>
        <applicationid>23</applicationid>
        <applicationname>SSOTestWebApp</applicationname>
        <expires>1396103291389</expires>
    </params>
    <Url type="application/xml" method="POST"
         template="http://xxxxx.cloudapp.net/tokenservice/user/378d519c14b8acf068c4d7f020240f7e/get_usertoken_by_tokenid"/>
</applicationtoken>
```

Only one extractor exists: `getAppTokenIdFromAppToken`, using `/applicationtoken/params/applicationtokenID[1]`.

- The `[1]` predicate is defensive/habitual, not evidence of a real multi-value field: the fixture (and
  every other `params` child — `applicationid`, `applicationname`, `expires`) has exactly one
  `applicationtokenID`. If you ever see more than one in a live response, this helper silently takes the
  first and the other call sites (`SSOHelper.getUserTokenByTicket`/`getUserTokenByTokenID`) have no way to
  know that happened.
- `applicationid`, `applicationname`, `expires`, and the `<Url>` element's `template`/`method` attributes
  are never parsed out anywhere in `src/main` — `SSOHelper` rebuilds the target path itself as
  `tokenServiceResource.path("user/") + applicationTokenId + "/get_usertoken_by_userticket"` rather than
  reading `<Url template=...>`, so the fixture's `Url` element and the code's actual request path
  (`get_usertoken_by_userticket` / `get_usertoken_by_usertokenid`) don't even use the same verb as the
  fixture's own `get_usertoken_by_tokenid` — three different endpoint-name spellings exist across the
  fixture and the two real call sites. Don't treat the `<Url>` fixture value as the live route; it's
  stale/illustrative, not read by any code path.

## Practical use

- Adding a field extractor: copy the `DocumentBuilderFactory`/`XPath` boilerplate from any existing
  `XpathHelper` method, write the expression against the fixture shapes above, and validate it by
  dumping a real token XML (e.g. temporarily log `userTokenXml` in `LoginController.hello()`) rather than
  trusting the fixture alone — fixtures are illustrative dev data, not a contract.
- Debugging an empty field from the UI: check whether the method has a caller first (three of four
  `usertoken` extractors don't), then check whether the XPath's element name/casing matches the fixture
  exactly — e.g. `personRef` and `securitylevel` use inconsistent casing conventions in the same document,
  so don't assume a field name's casing from a sibling field.
