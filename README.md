# JWT Auth0 + Zuplo Demo

A Jupyter notebook demonstrating how [Zuplo](https://www.zuplo.com) can validate Auth0-issued JWTs at the API gateway level using the built-in [Auth0 JWT Auth Policy](https://zuplo.com/docs/policies/auth0-jwt-auth-inbound).

## What it does

1. Fetches an access token from Auth0 using the Resource Owner Password Grant (ROPG) flow
2. Calls a Zuplo echo endpoint with an **invalid** token → expects `401 Unauthorized`
3. Calls the same endpoint with the **valid** token → expects `200 OK`
4. Shows Zuplo observability: portal logs, OpenTelemetry traces, and consumer analytics via the `sub` claim

> **Note:** ROPG is deprecated in OAuth 2.1 and not recommended for production. It's used here for demo convenience. In a real application, use the Authorization Code Flow with PKCE.

## Setup

Install dependencies (using [uv](https://github.com/astral-sh/uv)):

```bash
uv sync
```

Create a `.env` file in the project root with your Auth0 credentials:

```env
AUTH0_DOMAIN=your-tenant.us.auth0.com
AUTH0_CLIENT_ID=your-client-id
AUTH0_CLIENT_SECRET=your-client-secret
AUTH0_AUDIENCE=https://your-api-identifier
AUTH0_USERNAME=testuser@example.com
AUTH0_PASSWORD=your-test-user-password
```

Then open and run `jwt-auth0-zuplo.ipynb`.

## Prerequisites

- An Auth0 tenant with:
  - A machine-to-machine or regular web application with ROPG enabled
  - A test user in the Auth0 Users section
  - An API configured with the audience matching `AUTH0_AUDIENCE`
- A Zuplo project with the Auth0 JWT Auth Policy applied to the `/echo` route
