# FakeStoreAPI login exploration

Date
- 2026-05-31

Scope
- Explore the public login endpoint before authoring JMeter.
- Validate the CSV credentials, response contract, possible throttling, and token semantics.

## Questions and answers

### 1. What is the exact successful response structure?
Answer
- A successful login returns a JSON object with one property named `token`.

Evidence
```text
{"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."}
HTTP/1.1 201 Created
```

### 2. Does the live API return HTTP 200 on success?
Answer
- No. The live endpoint returned HTTP 201 Created for every valid credential tested.

Evidence
```text
USER=donero
CURL_STATUS:201

USER=kevinryan
CURL_STATUS:201

USER=johnd
CURL_STATUS:201

USER=derek
CURL_STATUS:201

USER=mor_2314
CURL_STATUS:201
```

### 3. What HTTP status and body are returned for invalid credentials?
Answer
- Invalid credentials return HTTP 401 Unauthorized and a plain-text body.

Evidence
```text
HTTP/1.1 401 Unauthorized
username or password is incorrect
```

### 4. Are all credentials in credentials.csv valid?
Answer
- Yes. All 5 username/password pairs returned a token.

Evidence
```text
donero -> 201
kevinryan -> 201
johnd -> 201
derek -> 201
mor_2314 -> 201
```

### 5. Is there any X-RateLimit-* header or explicit throttling signal?
Answer
- No X-RateLimit-* headers were present in either the success or invalid response.
- The visible headers were mainly Express and Cloudflare headers.

Evidence
```text
access-control-allow-origin: *
x-powered-by: Express
cf-cache-status: DYNAMIC
server: cloudflare
```

### 6. Is the token decodable, and what claims does it contain?
Answer
- Yes. The token is a JWT. The decoded payload contains `sub`, `user`, and `iat`.

Evidence
```json
{"sub":2,"user":"mor_2314","iat":1780277543}
```

### 7. Does the JWT expose an expiry time?
Answer
- No `exp` claim was present in the decoded payload, so expiry cannot be inferred from the token.

Evidence
```text
Decoded payload keys: sub, user, iat
Missing key: exp
```

### 8. What is the average response time under normal no-load probing?
Answer
- The 5 valid manual curl probes averaged about 0.549 seconds.

Evidence
```text
donero    0.530706 s
kevinryan 0.537326 s
johnd     0.528484 s
derek     0.593211 s
mor_2314  0.555277 s
Average   0.549001 s
```

### 9. What happens if the same user logs in 10 times in about 5 seconds?
Answer
- All 10 requests succeeded with HTTP 201 and a token.
- No throttling or lockout was observed.
- Tokens repeated when two requests landed in the same second because the payload `iat` value was identical.

Evidence
```text
ITER=1 STATUS=201 TIME_S=0.527229
ITER=2 STATUS=201 TIME_S=0.543806
...
ITER=10 STATUS=201 TIME_S=0.556458
```

### 10. Does the invalid-login response follow the same JSON contract?
Answer
- No. The invalid-login response body is plain text, not JSON.

Evidence
```text
Content-Type: text/html; charset=utf-8
username or password is incorrect
```

### 11. Is there evidence of caching in the login response?
Answer
- The response exposed `cf-cache-status: DYNAMIC`, which indicates the response was not served from a static cache.

Evidence
```text
cf-cache-status: DYNAMIC
```

### 12. Did any local tooling issue create false negatives during exploration?
Answer
- Yes. Passing inline JSON to `curl.exe --data` from PowerShell produced a local 400 Bad Request during early probing.
- Using `--data-binary @body.json` or PowerShell's HTTP client avoided that false signal.

Evidence
```text
Inline PowerShell curl attempt -> 400 Bad Request
Payload file with --data-binary -> 201 Created
Invoke-RestMethod -> 200/parsed success object with token field exposed by PowerShell client
```

### 13. Are the written acceptance rules internally consistent with the live service?
Answer
- Not fully. The requirement says successful responses must be HTTP 200, but the live service returned HTTP 201 for successful login.

Evidence
```text
Requirement expectation: HTTP 200
Observed live behavior: HTTP 201 Created
```

## Validated assumptions
- The CSV credentials are valid and reusable.
- The endpoint is reachable from the local machine.
- Successful responses contain a token that can be parsed as a JWT.
- No explicit rate-limit headers were visible.

## Discarded assumptions
- Successful login does not return HTTP 200 in this environment.
- Invalid login errors do not come back as JSON.
- PowerShell inline curl JSON is not a reliable probe method for this endpoint.

## Risks for the load test
- External public API behavior can vary by region, Cloudflare edge, or time of day.
- A strict HTTP 200 assertion will produce false failures against the real upstream contract.
- Duration spikes above 1.5 seconds can occur even when authentication succeeds.
- Missing rate-limit headers means throttling, if introduced later, would need to be inferred from status codes or latency changes.

## Final exploration takeaway
- The service is suitable for a CSV-driven login load test, but the functional success rule must reflect reality: valid logins currently return HTTP 201 with a token, not HTTP 200.