---
name: whydah-testwebapp-sso-handshake-and-response-bug
description: Explains the three raw HTTP calls SSOHelper makes to the Whydah token service (logonApplication, getUserTokenByTicket, getUserTokenByTokenID) and the response-body bug they all share. Use this when touching SSOHelper.java, debugging why a logon/usertoken call in TestWebApp returns garbage instead of XML, or writing new raw HttpClient calls in this codebase so the same mistake isn't copied.
---

# SSOHelper's SSO handshake and its response-reading bug

`src/main/java/net/whydah/sso/web/util/SSOHelper.java` makes three raw Apache
HttpClient 4.x calls against the Whydah token service. All three share one bug.

## The three calls

| Method | Endpoint (relative to `tokenServiceUri`) | POST params added (but see below) |
|---|---|---|
| `logonApplication()` | `/logon` | `applicationcredential` = `applicationCredential.toXML()` |
| `getUserTokenByTicket(appTokenXML, userticket)` | `user/<applicationTokenId>/get_usertoken_by_userticket` | `apptoken`, `userticket` |
| `getUserTokenByTokenID(appTokenXML, usertokenID)` | `user/<applicationTokenId>/get_usertoken_by_usertokenid` | `apptoken`, `usertokenid` |

`applicationTokenId` in the last two comes from
`XpathHelper.getAppTokenIdFromAppToken(appTokenXML)`, i.e. it's extracted by
XPath from the XML that `logonApplication()` returned — the handshake is
logon → extract token id from the response XML → use it in the URL path of
the next two calls. Callers (`LoginController.hello()`) chain
`ssoHelper.getUserTokenByTokenID(ssoHelper.logonApplication(), tokenId)` —
a fresh `logonApplication()` call every time a user token is fetched by
cookie, not a cached app token.

Param name constants live in `RequestHelper` (`APPLICATIONCREDENTIAL`,
`APPTOKEN`, `USERTICKET`, `USERTOKENID`), all plain `applicationcredential` /
`apptoken` / `userticket` / `usertokenid` strings.

## The bug: the response body is never actually read

All three methods end their try-block the same way:

```java
HttpResponse httpResponse = client.execute(postRequest);
int responseCode = httpResponse.getStatusLine().getStatusCode();
String responseAsString = httpResponse.getEntity().getContent().toString();
```

(`getUserTokenByTicket` / `getUserTokenByTokenID` name the variable
`userTokenXml` instead of `responseAsString`, same pattern.)

`getEntity().getContent()` returns an `InputStream`
(`EofSensorInputStream` in practice, from this HttpClient version). Calling
`.toString()` on it invokes `Object.toString()` — it does **not** read the
stream. The method returns something like
`"org.apache.http.conn.EofSensorInputStream@3a4f2c1"`, never the XML body,
and this happens on every successful call, not just failures.

**Fix pattern, if this is ever touched:** use
`org.apache.http.util.EntityUtils.toString(httpResponse.getEntity())` (already
on the classpath — `httpclient 4.5.14`, see `pom.xml`). Don't add a new
dependency for this.

## Why it's been invisible / downstream effect

- None of the three methods' null/empty guards catch it. `logonApplication()`'s
  return value is checked for `null` by nothing in `LoginController`, and
  `getUserTokenByTicket`/`getUserTokenByTokenID` only reject `appTokenXML`/
  `userticket` args that are `null` or empty — a garbage-but-non-empty
  `toString()` output sails through.
- The garbage string is then fed to
  `XpathHelper.getAppTokenIdFromAppToken(appTokenXML)`, which tries to parse
  it as XML with `DocumentBuilder`, fails, logs a `SAXParseException` at
  `error` level, and returns `""`. That empty string becomes
  `applicationTokenId` in the URL path, so the follow-up requests hit
  `.../user//get_usertoken_by_userticket` (double slash, empty id segment)
  instead of a real token-scoped path.
- `XpathHelper.getRealName()` / `getUserTokenId()` / `getLifespan()` /
  `getTimestamp()` fail the same way on bad input (same try/catch/log/`""`
  shape) — but those methods themselves are fine; they just never get valid
  input because of the bug above.
- Net effect: this fails *quietly*. No exception propagates out of
  `SSOHelper`; you just get empty names, empty tokens, and `error`-level XML
  parse log lines, which is why it's a good place to look first if "login
  resolves but the user's name is blank" or "usertoken is always rejected"
  comes up.

## Also noticed while reading this class (same methods)

In all three methods, a `List<NameValuePair> postParameters` is built and
populated — but it is never attached to `postRequest` (no
`setEntity(new UrlEncodedFormEntity(postParameters))` call anywhere in this
file). The `HttpPost` is constructed from a bare `URIBuilder.build()` with no
body, so independent of the response-reading bug above, the credential/token
params these methods assemble are never actually sent to the server either.
Flagging this because it's in the same three call sites and anyone fixing the
response-reading bug should fix this too rather than assume the request side
is fine.

## Scope note

This skill is about this one class's HTTP call pattern, not the general
"TestWebApp has no SDK, talks raw HTTP" framing (see `cantara-whydah` /
`whydah-sts-development` / `whydah-sdk-development` for that), and not about
XML-parsing correctness in `XpathHelper` or cookie handling in
`RequestHelper` — those are fine on their own and covered elsewhere.
