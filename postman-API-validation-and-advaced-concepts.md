 # Postman API Validation & Advanced Techniques 

 # Part 1 — API Validation

**Definition (overall):** API validation is the practice of programmatically asserting that an HTTP response meets expectations — correct status, structure, values, headers, and timing — so regressions are caught automatically instead of by manual inspection.

**How it works in Postman:** Assertions live in the **Post-response (Tests)** tab and use `pm.test(name, fn)` wrapping **Chai.js** assertions via `pm.expect()`.

```javascript
pm.test("descriptive name of the check", () => {
    pm.expect(actualValue).to.eql(expectedValue);
});
```

---

## 1. Status Code Validation

**Definition:** Verifies the server returned the expected HTTP status code (e.g., `200` OK, `201` Created, `401` Unauthorized). It is the fastest check — if the status is wrong, deeper body checks are usually meaningless.

**Example — exact code:**
```javascript
pm.test("Status code is 200 OK", () => {
    pm.response.to.have.status(200);
});
```

**Example — status class (any 2xx):**
```javascript
pm.test("Response is a 2xx success", () => {
    pm.expect(pm.response.code).to.be.within(200, 299);
});
```

**Example — one of several acceptable codes:**
```javascript
pm.test("Status is 200 or 204", () => {
    pm.expect([200, 204]).to.include(pm.response.code);
});
```

**Example — data-driven status check (from a CSV/JSON row):**
```javascript
pm.test("Status matches expected value from data file", () => {
    const expected = Number(pm.iterationData.get("expected_status"));
    pm.response.to.have.status(expected);
});
```

---

## 2. Response Body Validation

**Definition:** Checks the content of the response body — that expected fields exist, hold correct values, and have correct types. This is where most business-logic assertions live.

**Example — field-level checks:**
```javascript
pm.test("Body contains valid user data", () => {
    const body = pm.response.json();

    pm.expect(body).to.be.an("object");
    pm.expect(body.id).to.be.a("number");
    pm.expect(body.email).to.be.a("string").and.include("@");
    pm.expect(body.roles).to.be.an("array").that.is.not.empty;
    pm.expect(body.active).to.be.a("boolean");
});
```

**Example — plain-text body:**
```javascript
pm.test("Body contains success message", () => {
    pm.expect(pm.response.text()).to.include("created successfully");
});
```

**Example — deep equality (only for small, stable payloads):**
```javascript
pm.test("Body matches expected object exactly", () => {
    pm.expect(pm.response.json()).to.eql({
        id: 1,
        name: "Alice",
        active: true
    });
});
```

**Example — validate every element of an array:**
```javascript
pm.test("Every list item is well-formed", () => {
    pm.response.json().items.forEach((item, i) => {
        pm.expect(item.id, `items[${i}].id`).to.be.a("number");
        pm.expect(item.name, `items[${i}].name`).to.be.a("string").and.not.empty;
    });
});
```

---

## 3. Header Validation

**Definition:** Verifies response headers such as `Content-Type`, caching directives, rate-limit headers, or security headers (`X-Frame-Options`, `Strict-Transport-Security`). Header names are case-insensitive; `pm.response.headers.get()` handles that.

**Example — exact Content-Type:**
```javascript
pm.test("Content-Type is JSON", () => {
    pm.expect(pm.response.headers.get("Content-Type"))
        .to.eql("application/json; charset=utf-8");
});
```

**Example — tolerant match (server may add params):**
```javascript
pm.test("Content-Type is JSON (any charset)", () => {
    pm.expect(pm.response.headers.get("Content-Type"))
        .to.match(/^application\/json/);
});
```

**Example — presence + value of a security header:**
```javascript
pm.test("Security headers are present", () => {
    pm.expect(pm.response.headers.has("X-Frame-Options")).to.be.true;
    pm.expect(pm.response.headers.get("X-Frame-Options")).to.eql("DENY");
});
```

**Example — numeric rate-limit header:**
```javascript
pm.test("Rate-limit header is positive", () => {
    const limit = Number(pm.response.headers.get("X-RateLimit-Limit"));
    pm.expect(limit).to.be.above(0);
});
```

---

## 4. Response Time

**Definition:** Asserts the server responds within an acceptable budget. `pm.response.responseTime` is total round-trip time in **milliseconds** — a lightweight SLA/performance guard.

**Example — strict budget for a critical endpoint:**
```javascript
pm.test("Critical endpoint responds within 200ms", () => {
    pm.expect(pm.response.responseTime).to.be.below(200);
});
```

**Example — general budget:**
```javascript
pm.test("Response time is under 500ms", () => {
    pm.expect(pm.response.responseTime).to.be.below(500);
});
```

**Example — warn without failing:**
```javascript
if (pm.response.responseTime > 300) {
    console.warn(`Slow response: ${pm.response.responseTime}ms`);
}
```

**Example — log the timing for trend tracking:**
```javascript
console.log(`Response time: ${pm.response.responseTime}ms`);
```

---

## 5. JSON Validation

**Definition:** Confirms the response is parseable **JSON** and — more powerfully — that it **conforms to a JSON Schema** (types, required properties, formats, enums, nesting). Postman bundles the **tv4** validator.

**Example — validity + basic shape:**
```javascript
pm.test("Response is a valid JSON object", () => {
    pm.response.to.be.json;
    pm.expect(pm.response.json()).to.be.an("object");
});
```

**Example — full JSON Schema validation with tv4:**
```javascript
const schema = {
    type: "object",
    required: ["id", "name", "email", "roles"],
    properties: {
        id:    { type: "integer", minimum: 1 },
        name:  { type: "string", minLength: 1 },
        email: { type: "string", format: "email" },
        roles: {
            type: "array",
            items: { type: "string", enum: ["admin", "user", "guest"] },
            minItems: 1
        }
    },
    additionalProperties: false
};

pm.test("Response matches JSON schema", () => {
    const result = tv4.validateMultiple(pm.response.json(), schema, false, true);
    if (!result.valid) {
        console.log("Schema errors:", JSON.stringify(result.errors, null, 2));
    }
    pm.expect(result.valid).to.be.true;
});
```

**Example — check that a specific property exists in the raw body:**
```javascript
pm.test("Body has a 'data' property", () => {
    pm.response.to.have.jsonBody("data");
});
```

---

## 6. Error Response Validation

**Definition:** Validates **failure paths** — that bad input, missing auth, or forbidden actions return the correct status **and** a well-structured error payload that does not leak internals (no stack traces, no secrets). Error paths are commonly under-tested and are a security risk.

**Example — structured error contract (404):**
```javascript
pm.test("404 returns a structured error body", () => {
    pm.response.to.have.status(404);

    const body = pm.response.json();
    pm.expect(body).to.have.property("error");
    pm.expect(body.error.code).to.be.a("string").and.not.empty;
    pm.expect(body.error.message).to.be.a("string").and.not.empty;
});
```

**Example — no information leakage:**
```javascript
pm.test("Error response does not leak internals", () => {
    const raw = pm.response.text();
    pm.expect(raw).to.not.match(/stack trace|at Object\.|node_modules|SQLException/i);
    pm.expect(raw).to.not.match(/password|secret|api[_-]?key/i);
});
```

**Example — data-driven negative test (columns: `expected_status`, `expected_error_code`):**
```javascript
pm.test("Negative case returns expected status", () => {
    const expected = Number(pm.iterationData.get("expected_status"));
    pm.response.to.have.status(expected);
});

pm.test("Negative case returns expected error code", () => {
    const expectedCode = pm.iterationData.get("expected_error_code");
    if (expectedCode) {
        pm.expect(pm.response.json().error.code).to.eql(expectedCode);
    }
});
```

**Example — 401 vs 403 distinction:**
```javascript
pm.test("Missing token yields 401 with WWW-Authenticate", () => {
    pm.response.to.have.status(401);
    pm.expect(pm.response.headers.has("WWW-Authenticate")).to.be.true;
});

pm.test("Insufficient scope yields 403 Forbidden", () => {
    pm.response.to.have.status(403);
});
```

---

# Part 2 — Advanced Postman

### Variable scope precedence (memorize)

From **highest** to **lowest** priority:

```
Local (pm.variables / data file)  >  Data (iterationData)
>  Environment  >  Collection  >  Global
```

A higher scope **shadows** a lower one of the same name. Always choose the **narrowest scope that works**.

---

## 7. Environment Variables

**Definition:** Key–value pairs scoped to a named **environment** (`Dev`, `Staging`, `Prod`). The standard way to swap base URLs, credentials, and tenant IDs without editing requests. Selected via the environment selector; exportable as JSON for Newman/CI.

**Example — read, write, unset in scripts:**
```javascript
// Reference in URL/headers/body with: {{baseUrl}}
const baseUrl = pm.environment.get("baseUrl");

pm.environment.set("authToken", "eyJhbGciOi...");
pm.environment.unset("authToken");
```

**Example — capture a token from a response:**
```javascript
pm.test("Capture new token", () => {
    pm.environment.set("authToken", pm.response.json().access_token);
});
```

**Example — exported environment file (`staging.postman_environment.json`):**
```json
{
  "name": "Staging",
  "values": [
    { "key": "baseUrl", "value": "https://staging.api.example.com", "enabled": true },
    { "key": "authToken", "value": "", "enabled": true, "type": "secret" }
  ],
  "_postman_variable_scope": "environment"
}
```

**Example — run with the environment in Newman:**
```bash
newman run collection.json -e staging.postman_environment.json
```

> **Security:** Mark secrets with `"type": "secret"` (masked in the UI). Never commit real tokens; inject them from the CI secret store.

---

## 8. Collection Variables

**Definition:** Key–value pairs scoped to the **entire collection**. Ideal for shared constants (`apiVersion`) and for values requests pass to each other (a created resource ID) during a run.

**Example — set, read, unset:**
```javascript
pm.collectionVariables.set("apiVersion", "v2");
pm.collectionVariables.set("createdUserId", pm.response.json().id);

const version = pm.collectionVariables.get("apiVersion");
pm.collectionVariables.unset("createdUserId");
```

**Example — use inside a request URL:**
```
GET {{baseUrl}}/{{apiVersion}}/users/{{createdUserId}}
```

**Example — clear stale state at the start of a run (collection-level Pre-request):**
```javascript
pm.collectionVariables.unset("createdUserId");
pm.collectionVariables.unset("authToken");
```

**When to use which scope:**

| Scope | Lifetime | Best for |
|---|---|---|
| **Collection** | Whole collection run | Shared constants, IDs passed between requests |
| **Environment** | Whole environment | Base URLs, credentials, per-stage config |
| **Global** | All collections in workspace | Rare cross-collection values (use sparingly) |
| **Local / `pm.variables`** | Current request/iteration | Temporary computed values |

---

## 9. Global Variables

**Definition:** Key–value pairs available to **every collection in the workspace**. Because they leak across collections and are hard to trace, use them sparingly — e.g., a shared `userAgent` or `defaultTimeout`.

**Example — set, read, unset:**
```javascript
pm.globals.set("defaultTimeout", 5000);
const timeout = pm.globals.get("defaultTimeout");
pm.globals.unset("defaultTimeout");
```

**Example — scope-agnostic lookup (resolves environment → collection → global):**
```javascript
const timeout = pm.variables.get("defaultTimeout");
```

**Example — exported globals file:**
```json
{
  "name": "My Workspace Globals",
  "values": [
    { "key": "userAgent", "value": "PostmanRuntime/QA", "enabled": true }
  ],
  "_postman_variable_scope": "globals"
}
```

> **Warning:** Globals are the most common cause of "why is this variable the wrong value?" confusion. Prefer collection or environment scope.

---

## 10. Dynamic Variables

**Definition:** Built-in variables prefixed with `$` that Postman generates **fresh on every request** — random names, emails, UUIDs, timestamps, integers. Written inline as `{{$name}}`; no setup required. Ideal for unique test data that must not collide between runs.

**Common dynamic variables:**

| Variable | Produces |
|---|---|
| `{{$guid}}` / `{{$randomUUID}}` | Random UUID v4 |
| `{{$timestamp}}` | Unix timestamp (seconds) |
| `{{$isoTimestamp}}` | ISO 8601 timestamp |
| `{{$randomInt}}` | Random integer 0–1000 |
| `{{$randomEmail}}` | Random email address |
| `{{$randomFirstName}}` / `{{$randomLastName}}` / `{{$randomFullName}}` | Random names |
| `{{$randomUserName}}` | Random username |
| `{{$randomPassword}}` | Random password |
| `{{$randomPhoneNumber}}` | Random phone number |
| `{{$randomCity}}` / `{{$randomCountry}}` | Random location |
| `{{$randomBoolean}}` | Random true/false |
| `{{$randomIP}}` / `{{$randomIPV6}}` | Random IP address |
| `{{$randomBankAccount}}` | Random bank account number |

**Example — request body using dynamic data:**
```json
{
  "id": "{{$guid}}",
  "email": "{{$randomEmail}}",
  "name": "{{$randomFullName}}",
  "createdAt": "{{$isoTimestamp}}",
  "score": {{$randomInt}}
}
```

**Example — capture a dynamic value in a Pre-request so it can be asserted later:**
```javascript
// Pre-request Script
const generatedEmail = pm.variables.replaceIn("{{$randomEmail}}");
pm.collectionVariables.set("testEmail", generatedEmail);

// Post-response Script — verify the server echoed back the same value
pm.test("Server persisted the submitted email", () => {
    pm.expect(pm.response.json().email)
        .to.eql(pm.collectionVariables.get("testEmail"));
});
```

> **Important:** Dynamic variables are resolved **per request** — `{{$guid}}` in two requests produces **two different GUIDs**. To reuse one generated value, generate it in a Pre-request script and store it in a variable.

---

## 11. Pre-request Scripts

**Definition:** JavaScript that runs **before** a request is sent. Used to compute signatures, refresh tokens, generate test data, set headers dynamically, or conditionally skip a request. Has full access to `pm.*` variable APIs and the outgoing request (`pm.request`).

**Example — dynamic headers + HMAC signature:**
```javascript
const ts = Date.now();
const apiKey = pm.environment.get("apiKey");

const signature = CryptoJS.HmacSHA256(`${ts}`, apiKey).toString();

pm.request.headers.add({ key: "X-Timestamp", value: String(ts) });
pm.request.headers.upsert({ key: "X-Signature", value: signature });
```

**Example — generate unique test data and store it for later assertions:**
```javascript
const uniqueEmail = `qa+${Date.now()}@example.com`;
pm.collectionVariables.set("newUserEmail", uniqueEmail);
pm.collectionVariables.set("newUserPassword", "Str0ng!Pass" + Math.floor(Math.random() * 9999));

const body = {
    email: pm.collectionVariables.get("newUserEmail"),
    password: pm.collectionVariables.get("newUserPassword")
};
pm.request.body.update(JSON.stringify(body));
```

**Example — refresh an expired token before sending:**
```javascript
const expiresAt = Number(pm.environment.get("tokenExpiresAt") || 0);

if (Date.now() >= expiresAt) {
    const login = {
        url: pm.environment.get("baseUrl") + "/auth/token",
        method: "POST",
        header: { "Content-Type": "application/json" },
        body: {
            mode: "raw",
            raw: JSON.stringify({
                client_id: pm.environment.get("clientId"),
                client_secret: pm.environment.get("clientSecret")
            })
        }
    };

    pm.sendRequest(login, (err, res) => {
        if (err) { console.error(err); return; }
        const json = res.json();
        pm.environment.set("authToken", json.access_token);
        pm.environment.set("tokenExpiresAt", String(Date.now() + json.expires_in * 1000));
    });
}
```

**Example — skip a request conditionally:**
```javascript
if (pm.environment.get("skipDestructiveTests") === "true") {
    pm.execution.skipRequest();   // request is not sent
}
```

---

## 12. Post-response Scripts

**Definition:** JavaScript that runs **after** the response is received (the "Tests" tab). Used for **assertions** and for **extracting data into variables** so later requests can use it (the foundation of chaining).

**Example — assert + extract for the next request:**
```javascript
// 1) Assert
pm.test("201 Created with id", () => {
    pm.response.to.have.status(201);
    pm.expect(pm.response.json().id).to.be.a("number");
});

// 2) Extract for the next request
const body = pm.response.json();
pm.collectionVariables.set("createdUserId", body.id);
pm.collectionVariables.set("userLocation", pm.response.headers.get("Location"));
```

**Example — extract from an array (find a specific record):**
```javascript
const users = pm.response.json();
const target = users.find(u => u.email === pm.collectionVariables.get("newUserEmail"));

pm.test("Newly created user appears in the list", () => {
    pm.expect(target, "user not found").to.not.be.undefined;
});

if (target) {
    pm.collectionVariables.set("createdUserId", target.id);
}
```

**Example — branch on status code:**
```javascript
if (pm.response.code === 200) {
    pm.collectionVariables.set("authToken", pm.response.json().token);
} else {
    console.warn("Auth failed:", pm.response.text());
    pm.test("Auth should succeed", () => pm.response.to.have.status(200));
}
```

**Example — dynamic test naming from iteration data:**
```javascript
const username = pm.iterationData.get("username");

pm.test(`Login works for user "${username}"`, () => {
    pm.response.to.have.status(200);
    pm.expect(pm.response.json().user).to.eql(username);
});
```

---

## 13. JavaScript in Postman

**Definition:** Postman runs scripts in a **sandboxed Node.js-like runtime**. You get standard JavaScript (ES6+), the `pm.*` APIs, `console.*` logging, and a set of built-in libraries: `CryptoJS`, `tv4`, `xml2js`, `cheerio`, `lodash` (as `_`), `atob`/`btoa`, `uuid`, and `pm.sendRequest`. You do **not** have `require()` for arbitrary npm packages, the DOM, or the filesystem.

**Key `pm` APIs:**

| API | Purpose |
|---|---|
| `pm.test(name, fn)` | Define a test |
| `pm.expect(v)` | Chai assertion |
| `pm.response` | Status, headers, body, responseTime |
| `pm.request` | Mutate the outgoing request |
| `pm.environment` / `pm.collectionVariables` / `pm.globals` / `pm.variables` | Variable scopes |
| `pm.iterationData` | Current data-file row |
| `pm.sendRequest(req, cb)` | Fire another HTTP request |
| `pm.execution.setNextRequest(name)` | Control collection flow |
| `pm.execution.skipRequest()` | Skip the current request |
| `pm.visualizer.set(tpl, data)` | Render a custom HTML report |

**Example — Base64 encode + hash with built-ins:**
```javascript
const credentials = `${pm.environment.get("username")}:${pm.environment.get("password")}`;
const basicAuth = "Basic " + btoa(credentials);
const hash = CryptoJS.SHA256("payload").toString();

pm.request.headers.upsert({ key: "Authorization", value: basicAuth });
pm.collectionVariables.set("payloadHash", hash);
```

**Example — parse XML with `xml2js`:**
```javascript
const parser = xml2js.parseString;
const xml = pm.response.text();

parser(xml, { explicitArray: false }, (err, result) => {
    pm.test("XML parsed with root element", () => {
        pm.expect(err).to.be.null;
        pm.expect(result).to.be.an("object");
    });
    pm.collectionVariables.set("orderId", result.order.id);
});
```

**Example — logging (view in Postman Console: Ctrl/Cmd + Alt + C):**
```javascript
console.log("baseUrl:", pm.environment.get("baseUrl"));
console.info("Response time:", pm.response.responseTime, "ms");
console.warn("Deprecated endpoint used");
console.error("Unexpected payload:", pm.response.text());
```

**Example — custom visual report:**
```javascript
pm.visualizer.set(`
  <h3>User: {{name}}</h3>
  <p>Email: {{email}}</p>
`, pm.response.json());
```

---

## 14. API Chaining

**Definition:** Passing data from one request's response into a later request (or controlling execution order), so a collection behaves like a real workflow — e.g., **Login → Get Token → Create Resource → Read Resource → Delete Resource**. Two mechanisms: **variable extraction** and **flow control** (`pm.execution.setNextRequest`).

### Example A — Sequential chaining via variables (standard approach)

**Request 1 — Login → store the token (Post-response):**
```javascript
pm.test("Login returns 200", () => pm.response.to.have.status(200));

const body = pm.response.json();
pm.collectionVariables.set("authToken", body.access_token);
pm.collectionVariables.set("refreshToken", body.refresh_token);
```

**Request 2 — Create resource → store the ID (Post-response):**
```javascript
// Pre-request header uses: Authorization: Bearer {{authToken}}
pm.response.to.have.status(201);
const user = pm.response.json();
pm.collectionVariables.set("createdUserId", user.id);
pm.collectionVariables.set("createdUserEmail", user.email);
```

**Request 3 — Read the created resource:**
```javascript
// GET /users/{{createdUserId}}
pm.test("Fetched user matches the one we created", () => {
    const fetched = pm.response.json();
    pm.expect(fetched.id).to.eql(Number(pm.collectionVariables.get("createdUserId")));
    pm.expect(fetched.email).to.eql(pm.collectionVariables.get("createdUserEmail"));
});
```

**Request 4 — Delete and verify cleanup:**
```javascript
// DELETE /users/{{createdUserId}}
pm.test("Delete returns 204", () => pm.response.to.have.status(204));

pm.sendRequest({
    url: `${pm.environment.get("baseUrl")}/users/${pm.collectionVariables.get("createdUserId")}`,
    method: "GET",
    header: { Authorization: `Bearer ${pm.collectionVariables.get("authToken")}` }
}, (err, res) => {
    pm.test("Deleted user is no longer retrievable (404)", () => {
        pm.expect(res.code).to.eql(404);
    });
});
```

### Example B — Conditional flow control

**Definition:** Jump to a specific request by name instead of relying on folder order — useful for cleanup-only paths or early exits.

```javascript
// Post-response of "Create User"
if (pm.response.code !== 201) {
    pm.execution.setNextRequest("Cleanup Test Data");
} else {
    pm.collectionVariables.set("createdUserId", pm.response.json().id);
    pm.execution.setNextRequest("Get User");
}
```

### Example C — Chain inside a single script with `pm.sendRequest`

```javascript
const login = {
    url: pm.environment.get("baseUrl") + "/auth/login",
    method: "POST",
    header: { "Content-Type": "application/json" },
    body: { mode: "raw", raw: JSON.stringify({ user: "qa", pass: "secret" }) }
};

pm.sendRequest(login, (err, loginRes) => {
    if (err) { console.error(err); return; }
    const token = loginRes.json().access_token;

    pm.sendRequest({
        url: pm.environment.get("baseUrl") + "/me",
        method: "GET",
        header: { Authorization: `Bearer ${token}` }
    }, (err2, meRes) => {
        pm.test("/me returns the authenticated user", () => {
            pm.expect(meRes.code).to.eql(200);
            pm.expect(meRes.json()).to.have.property("id");
        });
    });
});
```

> **Chaining checklist:** (1) guard extraction with a status check; (2) `unset` stale variables at the start of the collection so old runs don't leak state; (3) keep chained variable names consistent and documented at the collection level.

---

## 15. Authentication

**Definition:** Postman supports the full range of auth schemes both **natively** (the Authorization tab) and **programmatically** (scripts), plus helpers for multi-step flows like OAuth 2.0. The core idea: **acquire a credential, store it in a secret-scoped variable, and attach it to every request** — via inherited collection auth or a Pre-request script.

### Example A — API Key (native)

Set **Authorization → API Key**: key name `X-API-Key`, value `{{apiKey}}` (an environment secret). Inherited by all requests in the collection.

### Example B — Bearer Token (native)

**Authorization → Bearer Token**, value `{{authToken}}`. The token comes from your login request or OAuth flow.

### Example C — Basic Auth (native or scripted)

Native: **Authorization → Basic Auth**, username `{{username}}`, password `{{password}}`.

Scripted equivalent:
```javascript
// Pre-request Script
const username = pm.environment.get("username");
const password = pm.environment.get("password");
const encoded = btoa(`${username}:${password}`);
pm.request.headers.upsert({ key: "Authorization", value: `Basic ${encoded}` });
```

### Example D — OAuth 2.0 (native "Get New Access Token")

**Authorization → OAuth 2.0**, fill in **Auth URL**, **Access Token URL**, **Client ID**, **Client Secret**, **Scope**, then click **Get New Access Token**. Reference `{{authToken}}` afterwards. For CI (where a browser is unavailable), obtain the token in a **Pre-request script** and cache it:

```javascript
// Pre-request Script — client_credentials flow, cached until expiry
const expiresAt = Number(pm.environment.get("oauthExpiresAt") || 0);

if (Date.now() < expiresAt - 30000) {
    console.log("OAuth token still valid, reusing");
} else {
    const req = {
        url: pm.environment.get("tokenUrl"),
        method: "POST",
        header: { "Content-Type": "application/x-www-form-urlencoded" },
        body: {
            mode: "urlencoded",
            urlencoded: [
                { key: "grant_type",    value: "client_credentials" },
                { key: "client_id",     value: pm.environment.get("clientId") },
                { key: "client_secret", value: pm.environment.get("clientSecret") },
                { key: "scope",         value: pm.environment.get("scope") }
            ]
        }
    };

    pm.sendRequest(req, (err, res) => {
        if (err) { console.error(err); return; }
        const json = res.json();
        pm.environment.set("authToken", json.access_token);
        pm.environment.set("oauthExpiresAt", String(Date.now() + json.expires_in * 1000));
    });
}
```

### Example E — JWT signing (HS256) in a Pre-request script

```javascript
const header  = { alg: "HS256", typ: "JWT" };
const payload = {
    iss: pm.environment.get("clientId"),
    sub: "test-user",
    aud: pm.environment.get("audience"),
    exp: Math.floor(Date.now() / 1000) + 300,
    iat: Math.floor(Date.now() / 1000)
};

const b64url = (obj) =>
    btoa(JSON.stringify(obj)).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");

const unsigned = `${b64url(header)}.${b64url(payload)}`;
const secret = pm.environment.get("jwtSecret");
const signature = CryptoJS.HmacSHA256(unsigned, secret)
    .toString(CryptoJS.enc.Base64)
    .replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");

pm.environment.set("signedJwt", `${unsigned}.${signature}`);
// Then use header: Authorization: Bearer {{signedJwt}}
```

### Example F — Negative auth tests (must-have)

```javascript
// Request sent with NO token should be rejected
pm.test("Request without token returns 401", () => {
    pm.response.to.have.status(401);
    pm.expect(pm.response.headers.get("WWW-Authenticate")).to.exist;
});

// Request with a tampered token should be rejected
pm.test("Tampered token returns 401", () => {
    pm.response.to.have.status(401);
});
```

**Auth best practices:**
- Store all secrets in **environment variables marked `secret`**; never inline them in requests.
- Put shared auth on the **collection** (Authorization tab → "Inherit auth from parent").
- **Refresh proactively** (compare expiry in a Pre-request script) instead of reacting to 401s.
- In CI, inject secrets via the pipeline's secret store and **redact** reports containing request headers.
- Always test **unauthorized/forbidden paths**, not just the happy path.

---

# Appendices

## A. Where Does Each Script Go?

| Need | Script location | Key API |
|---|---|---|
| Generate data / sign request / refresh token | **Pre-request** | `pm.variables.replaceIn`, `pm.sendRequest`, `pm.request.headers.upsert` |
| Assert status / body / headers / timing | **Post-response (Tests)** | `pm.response.to.have.*`, `pm.expect` |
| Pass an ID to the next request | **Post-response** | `pm.collectionVariables.set` |
| Control which request runs next | **Post-response** | `pm.execution.setNextRequest` |
| Clear state before a run | **Collection-level Pre-request** | `pm.collectionVariables.unset` |
| Per-stage config | **Environment** | `pm.environment.get/set` |

## B. Validation Cheat Sheet

```javascript
// Status
pm.response.to.have.status(200);
pm.expect(pm.response.code).to.be.within(200, 299);

// Body
pm.expect(pm.response.json().name).to.be.a("string");
pm.expect(pm.response.text()).to.include("ok");

// Headers
pm.expect(pm.response.headers.get("Content-Type")).to.match(/^application\/json/);
pm.expect(pm.response.headers.has("X-Request-Id")).to.be.true;

// Timing
pm.expect(pm.response.responseTime).to.be.below(500);

// JSON
pm.response.to.be.json;
pm.expect(tv4.validate(pm.response.json(), schema)).to.be.true;

// Errors
pm.response.to.have.status(400);
pm.expect(pm.response.json().error.code).to.eql("INVALID_INPUT");
pm.expect(pm.response.text()).to.not.match(/stack trace|password/i);
```

## C. Variable Scope Cheat Sheet

```javascript
pm.variables.get("x");              // local (current request/iteration)
pm.iterationData.get("x");          // current data-file row
pm.environment.get("x");            // environment
pm.collectionVariables.get("x");    // collection
pm.globals.get("x");                // global
```

## D. TL;DR

- **Validation** = `pm.test()` + `pm.expect()` in the **Post-response** tab, covering status, body, headers, timing, JSON schema, and **error paths**.
- **Variables** have four scopes; remember **Local > Data > Environment > Collection > Global** and prefer the narrowest.
- **Dynamic variables** (`{{$guid}}`, `{{$randomEmail}}`) give fresh test data per request; capture them in a variable to reuse one value.
- **Pre-request scripts** prepare (sign, refresh, generate); **post-response scripts** assert and **extract** for chaining.
- **Chaining** = store IDs/tokens in collection variables + `pm.execution.setNextRequest` for flow control.
- **Auth** = acquire → store as a secret variable → attach via inherited collection auth or a Pre-request script → **test the 401/403 paths too**.
