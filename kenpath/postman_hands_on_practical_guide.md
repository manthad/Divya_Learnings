# Postman: two-week hands-on notes

Practice API: `https://restful-booker.herokuapp.com`. Original schedule: 5–18 October 2026. These are reusable exercises, not a new execution report.

**Memory flow:** send request → inspect response → compare expected result → automate checks → rerun.

Use the booking you create, not a hardcoded shared booking ID. Public sandbox records and behavior can change. Example status codes below are API-specific, not universal rules. [Sandbox API documentation](https://restful-booker.herokuapp.com/apidoc/index.html)

## Week 1: requests and responses

### Day 1: the HTTP idea

- **Client:** requester, such as Postman or a browser.
- **Server:** processes the request and returns a result.
- **Request:** method + URL/path + headers + optional body.
- **Response:** status + headers + body; Postman also displays time and size.
- **Stateless:** each request supplies its needed context/authentication. Servers can still store records and sessions.

Goal: explain these five points in your own words. Postman lets you test without building a frontend.

### Day 2: CRUD methods

| Method and path | Purpose | Example result |
| --- | --- | --- |
| `GET /booking` | List booking IDs. | `200`, array such as `[{"bookingid":1}]`. |
| `POST /booking` | Create a booking from JSON. | `200`, generated `bookingid` plus `booking` object. Other APIs may use `201`. |
| `GET /booking/<id>` | Read one booking. | `200`, stored booking fields. |
| `PUT /booking/<id>` | Replace the full booking; send required fields and auth. | `200`, updated object. |
| `PATCH /booking/<id>` | Change selected fields with auth. | `200`, updated object. |
| `DELETE /booking/<id>` | Remove the test booking with auth. | This sandbox uses `201 Created`; a later GET should return `404`. |

For POST/PUT/PATCH, set `Content-Type: application/json`; use **Body → raw → JSON**. `Accept: application/json` requests a JSON response.

Base creation body:

```json
{
  "firstname": "Alex",
  "lastname": "Brown",
  "totalprice": 111,
  "depositpaid": true,
  "bookingdates": {"checkin": "2026-11-01", "checkout": "2026-11-05"},
  "additionalneeds": "Breakfast"
}
```

POST returns a structure such as `{"bookingid":1042,"booking":{...}}`; `1042` is only an example. Save your returned ID.

For the PUT exercise, reuse the full body with `firstname=James`, `totalprice=150`, `depositpaid=false`, checkout `2026-11-07`, and `additionalneeds=Late Checkout`. PATCH with `{"firstname":"Oliver"}` should change only that field. Generate a token first, then send `Cookie: token=<token>` for writes requiring authentication.

### Day 3: status-code cheat sheet

| Class / code | Meaning |
| --- | --- |
| `2xx`: `200`, `201`, `204` | Success; API contract determines the exact code. |
| `3xx` | Redirection. |
| `400` | Invalid request syntax/data. |
| `401` | Missing or invalid authentication. |
| `403` | Server refuses access; can occur even without an authenticated identity. |
| `404` | Resource not found. |
| `500` | Server-side failure. |

Practice GET, authenticated DELETE, malformed JSON, missing authentication, a nonexistent ID, and an empty body. Do not assume bad login must return `401`; inspect this API's actual response contract.

### Day 4: Postman interface

1. Choose method and URL; **Send** runs the request, **Save** stores it in a collection. Shortcut: `Ctrl+S` or `Cmd+S`.
2. Use **Params**, **Headers**, **Body**, and **Scripts** to configure it.
3. Inspect response status, time in milliseconds, size, body, and headers such as `Content-Type`, `Date`, and `Connection`.

Try `GET /ping`; this sandbox's documented health response uses `201 Created` and body `Created`.

### Day 5: where data goes

**Memory cue:** path identifies which record; query narrows a search; headers describe the message; body carries submitted data.

- Path: `/booking/2`.
- Query: add `firstname=Alex` in Params to form `/booking?firstname=Alex`. Expect matching booking IDs, not necessarily the full bookings.
- Header `Content-Type` describes the request body; `Accept` describes desired response format.
- JSON needs double-quoted keys, valid types, and matching braces.

### Day 6: save a small collection

Create `Week 1 - API Fundamentals` with four requests: **Health Check**, **Get All Bookings**, **Create New Booking**, **Get Single Booking by ID**.

For the creation practice, use the base body with Sarah Connor, price `250`, deposit `true`, dates `2026-12-01` to `2026-12-10`, and `Car rental`. Save its generated ID, then GET that booking and compare the fields.

### Day 7: five negative cases

| Input / action | What to investigate |
| --- | --- |
| GET a nonexistent ID, such as `99999999` | Usually `404`, `Not Found`. |
| POST `{"firstname":"Incomplete"}` or `{}` | Missing-field handling; old examples showed `500`, but record the actual response. |
| Wrong types: price `"one-hundred-dollars"`, deposit `"yes"`, dates `"tomorrow"`/`"next-week"` | Validation behavior; the older guide listed `500`, not a freshly verified result. |
| Missing closing brace: `{"firstname":"Broken JSON"` | Malformed JSON, normally `400`. |
| DELETE without Cookie/auth | Sandbox typically `403`, `Forbidden`. |

Record **expected and actual** separately. A server's `500` on invalid data is something to investigate, not a general validation standard or proof of its internal cause.

## Week 2: variables, checks, and regression

### Day 8: authentication

`POST /auth`, JSON body below, returns a token for valid public sandbox credentials:

```json
{"username":"admin","password":"password123"}
```

| Authentication form | Placement |
| --- | --- |
| Bearer token | `Authorization: Bearer <token>` |
| API key | Provider-defined header or query parameter. |
| Restful-Booker cookie token | `Cookie: token=<token>` |

These sandbox credentials are exercise data. Follow each real API's required authentication scheme.

### Day 9: environments and variables

Create/select **Booker-Environment** with `base_url=https://restful-booker.herokuapp.com`, plus initially empty `token` and `booking_id`. Save it; check local/shared value settings in your Postman version.

Use `{{base_url}}/ping`; hover over the variable to confirm its resolved value. Reusable placeholders avoid editing every request when an environment changes.

### Day 10: organize the suite

Create **Restful Booker Automated Suite**:

```text
01 - Auth: POST Create Token
02 - Booking Operations: POST Create, GET Read, PUT Update, PATCH Update, DELETE Remove
03 - Negative Tests: GET Non-existent ID, DELETE Without Auth
```

Collections share settings and scripts and can run in batches. Newman can support command-line/CI execution. Keep deletion after checks that need the record; for an unauthorized-delete test, ensure no auth is inherited or sent through the cookie jar.

### Day 11: assertion basics

In **Scripts → Post-response**, formerly **Tests**, `pm.test` names a check, `pm.response` reads the response, and `pm.expect` asserts a condition.

For `GET {{base_url}}/booking`:

```js
pm.test("Status is 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Response below 1500 ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(1500);
});
pm.test("Response is an array", function () {
    pm.expect(pm.response.json()).to.be.an("array");
});
```

Send and inspect **Test Results**. `1500 ms` is an exercise threshold, not an agreed performance SLA. Equivalent status assertion: `pm.expect(pm.response.code).to.eql(200)`.

### Day 12: run the collection

Select the collection → **Run** → choose **Booker-Environment**, one iteration, and an example `100 ms` delay. Inspect each request's status, timing, and assertion results.

**Regression:** repeat a known suite after changes to detect broken existing behavior. One fast request is not a load test.

### Day 13: six linked checks

For this exercise, create Bruce Wayne with price `999`, deposit `true`, dates `2026-11-10` to `2026-11-20`, and `Cave access` using the same full-body structure.

**Auth request:**

```js
pm.test("1. Auth status is 200", function () {
    pm.response.to.have.status(200);
});
pm.test("2. Token returned", function () {
    const data = pm.response.json();
    pm.expect(data.token).to.be.a("string").and.not.empty;
    pm.environment.set("token", data.token);
});
```

**Create request:**

```js
pm.test("3. Booking ID is numeric", function () {
    const data = pm.response.json();
    pm.expect(data.bookingid).to.be.a("number");
    pm.environment.set("booking_id", data.bookingid);
});
pm.test("4. Firstname matches", function () {
    pm.expect(pm.response.json().booking.firstname).to.eql("Bruce");
});
```

**Read request**, `GET {{base_url}}/booking/{{booking_id}}`:

```js
pm.test("5. Content-Type is JSON", function () {
    pm.expect(pm.response.headers.get("Content-Type")).to.include("application/json");
});
pm.test("6. Deposit is paid", function () {
    pm.expect(pm.response.json().depositpaid).to.be.true;
});
```

**Remember:** save the token and generated ID from earlier responses, then reuse them. This is request chaining.

### Day 14: prove the checks can fail

1. Run the baseline and inspect all six results.
2. Temporarily expect `"Clark"` instead of `"Bruce"`. The firstname check should fail with expected/actual details.
3. Change the read URL to `/booking/invalid99999` and add a `200` status assertion. If it returns `404`, that assertion should fail; JSON checks may fail too.
4. Restore the correct URL/assertion and rerun. Record both passing and deliberately failing runs.

Changing an assertion to an impossible value tests the check itself. Invalid requests test API behavior. Keep these two purposes separate; a red test alone does not prove an application bug.
