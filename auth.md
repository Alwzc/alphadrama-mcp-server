# AlphaDrama auth.md

> Authentication and API key provisioning guide for AI agents, MCP clients, and server-to-server integrations using AlphaDrama.

## Audience

- External AI assistants and MCP clients connecting to AlphaDrama tools (`POST /api/v1/open/mcp`).
- Server-to-server workflows automating oral product video creation (`POST /api/v1/open/videos`) or open publishing (`POST /api/v1/open/publish/jobs`).

## Discovery Endpoints

- API Catalog (RFC 9727): `https://www.getalphadrama.com/.well-known/api-catalog`
- OpenAPI 3.1 Spec: `https://www.getalphadrama.com/openapi.json`
- Human API Docs: `https://www.getalphadrama.com/docs`
- MCP Server Card (SEP-1649): `https://www.getalphadrama.com/.well-known/mcp/server-card.json`
- Agent Skills Index (v0.2.0): `https://www.getalphadrama.com/.well-known/agent-skills/index.json`
- LLM Summary: `https://www.getalphadrama.com/llms.txt`

## 1. Account Registration & User Session (JWT)

Interactive sign-up requires email verification (and Cloudflare Turnstile when enabled on web):

1. Send email verification code: `POST /api/v1/auth/send-code` with `{"email": "<user@example.com>", "turnstile_token": "<token>"}`.
2. Create account: `POST /api/v1/auth/register` with `{"email": "<user@example.com>", "password": "<password>", "name": "<name>", "code": "<code>", "turnstile_token": "<token>"}`.
3. Or sign in with existing credentials: `POST /api/v1/auth/login` with `{"email": "<user@example.com>", "password": "<password>", "turnstile_token": "<token>"}`.

Authenticated user endpoints accept `Authorization: Bearer <jwt>`.

## 2. Provisioning an Open Platform API Key

Once the user holds a valid session JWT (`Authorization: Bearer <jwt>`), manage Open Platform API keys via:

- List keys: `GET /api/v1/open-keys`
- Create key: `POST /api/v1/open-keys` (returns the plaintext `api_key` once on creation)
- Rotate key: `POST /api/v1/open-keys/:id/rotate`
- Delete key: `DELETE /api/v1/open-keys/:id`

## 3. Calling Open Platform & MCP Endpoints

Send the Open Platform API key in either header:

- `X-Api-Key: <api_key>`
- `Authorization: Bearer <api_key>`

Supported Open Platform endpoints:

- MCP JSON-RPC 2.0 (Streamable HTTP): `POST https://www.getalphadrama.com/api/v1/open/mcp`
- Account & trial snapshot: `GET https://www.getalphadrama.com/api/v1/open/account`
- Create oral product video job: `POST https://www.getalphadrama.com/api/v1/open/videos`
- List video jobs: `GET https://www.getalphadrama.com/api/v1/open/videos`
- Get video job status/result: `GET https://www.getalphadrama.com/api/v1/open/videos/:id`

## 4. Free Capabilities & Billing Safeguards

- Ad-law & platform compliance check (`check_ad_compliance` via MCP) costs **0 credits**.
- Eligible new accounts receive **1 free 10s 480p oral product video trial** (pass `use_free_trial: true` in `generate_oral_video` or `POST /api/v1/open/videos`).
- Paid generations charge workspace credits strictly on the server; technical generation failures automatically refund credits in full.
- Never embed API keys or JWTs in client-side web pages or public repositories.

## Support

- Email: support@getalphadrama.com
