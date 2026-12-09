---
name: api-smoke-test
description: Smoke-tests any HTTP backend: finds the routes in the code, builds a test table per route group with at least one negative case, runs it with curl and reports PASS / FAIL / WARN with likely causes. Use when the user asks to test an API, check that endpoints work, or find out why a route fails.
---

# API Smoke Test

Test a backend's endpoints, report what works, what is broken and why.

## Usage

```
/api-smoke-test           — test all route groups
/api-smoke-test <group>   — test one group (for example auth)
```

## Safety first

Run against a local or staging server. Do not run against production unless the user explicitly says so: register and write tests create real records.

## Setup

1. Find the server entry point and the port it listens on.
2. Find the route definitions and list every method + path.
3. Check that the server is running (a health endpoint, or the root path):
   ```bash
   curl -s -o /dev/null -w "%{http_code}\n" http://localhost:<port>/health
   ```
   If it is not running, tell the user and stop.

## Build the test tables

Group the routes (for example auth, account, orders) and build one table per group. Include at least one negative test per group: wrong password, missing token, invalid body.

Example for an auth group:

| Test | Method | Endpoint | Body / Auth | Expected |
|------|--------|----------|-------------|----------|
| Register new user | POST | `/api/auth/register` | `{email, password}` | 201 or success body |
| Login, wrong password | POST | `/api/auth/login` | `{email, wrong password}` | 401 |
| Login | POST | `/api/auth/login` | `{email, password}` | token |
| Protected route, no token | GET | `/api/me` | none | 401 |
| Protected route | GET | `/api/me` | `Bearer <token>` | user object |

For register tests use a unique email such as `test_<timestamp>@example.com`.

## Run

1. Run each test with `curl`:
   ```bash
   curl -s -X POST http://localhost:<port>/api/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"test@example.com","password":"testpass"}' | jq .
   ```
2. For protected routes, get a token first, then send `Authorization: Bearer <token>`.
3. Mark each test:
   - ✅ PASS — expected status and response shape
   - ❌ FAIL — unexpected status code or response shape
   - ⚠️ WARN — works, but the response has unexpected fields
4. For each failure, read the route code and name the likely cause.

## Report

```
Results: 12/14 passed, 2 failed

FAILED:
- POST /api/orders → 500: "payment key not configured"
- GET /api/me → 401: auth middleware rejects a valid token
```

Then ask: "Show details for the failed tests?" or "Try to fix the failures?"
