---
anonymous_access: false
api_key_in: []
api_specs:
- filename: murmle-io-public-api-api-openapi.yml
  format: yaml
  label: Murmle public API
  slug: murmle-io-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murmle-io/openapi/murmle-io-public-api-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Murmle Authentication
name_suffix: Authentication
oauth_flows: []
overview: Murmle declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Murmle
provider_slug: murmle-io
scheme_count: 4
schemes:
- description: A key looks like pk_<prefix>_<secret> and is sent as a bearer token. A workspace owner creates keys in Console > Integrations > API keys, choosing a name and the scopes. The secret is shown once; Murmle stores only a hash. Keys are revoked, not deleted. A key belongs to a workspace, not a person. An unknown prefix, a wrong secret and a revoked key all return the same 401.
  key_format: pk_<prefix>_<secret>
  name: HTTPBearer
  scheme: bearer
  surface: REST API (/api/public/v1)
  type: http
  verification_endpoint: GET /api/public/v1/ping
- description: The MCP server needs sign-in (OAuth) - the user signs in, chooses a workspace and approves what the assistant may do.
  name: oauth2-mcp
  source: https://get.murmle.io/llms.txt
  surface: MCP server (https://app.murmle.io/mcp)
  type: oauth2
- description: The external platform signs a short-lived launch token (JWT with iss, aud, exp/nbf, jti, kid); each jti is accepted once.
  name: launch-jwt
  source: https://docs.murmle.io/integration/contract/errors-and-versioning/
  surface: Integration contract launches
  type: signed-jwt
- description: X-Murmle-Signature t=<ts>,v1=<lowercase hex HMAC-SHA256 over "<t>.<raw body>"> keyed with the signing secret; Murmle's reference tolerance is 300 seconds.
  name: webhook-hmac
  source: https://docs.murmle.io/integration/contract/webhooks-and-delivery/
  surface: Outbound webhooks
  type: hmac-signature
slug: murmle-io-authentication
source_filename: murmle-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.murmle.io/integration/rest-api/\ndocs: https://docs.murmle.io/integration/rest-api/\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  surface: REST API (/api/public/v1)\n  description: A key looks like pk_<prefix>_<secret> and is sent as a bearer token. A workspace owner creates keys in Console > Integrations > API keys, choosing a name and the scopes. The secret is shown once; Murmle stores only a hash. Keys are revoked, not deleted. A key belongs to a workspace, not a person. An unknown prefix, a wrong secret and a revoked key all return the same 401.\n  key_format: pk_<prefix>_<secret>\n  verification_endpoint: GET /api/public/v1/ping\n- name: oauth2-mcp\n  type: oauth2\n  surface: MCP server (https://app.murmle.io/mcp)\n  description: The MCP server needs sign-in (OAuth) - the user signs in, chooses a workspace and approves what the assistant may do.\n  source: https://get.murmle.io/llms.txt\n\
  - name: launch-jwt\n  type: signed-jwt\n  surface: Integration contract launches\n  description: The external platform signs a short-lived launch token (JWT with iss, aud, exp/nbf, jti, kid); each jti is accepted once.\n  source: https://docs.murmle.io/integration/contract/errors-and-versioning/\n- name: webhook-hmac\n  type: hmac-signature\n  surface: Outbound webhooks\n  description: X-Murmle-Signature t=<ts>,v1=<lowercase hex HMAC-SHA256 over \"<t>.<raw body>\"> keyed with the signing secret; Murmle's reference tolerance is 300 seconds.\n  source: https://docs.murmle.io/integration/contract/webhooks-and-delivery/\n"
source_yaml_url: https://artifacts.apis.io/murmle-io/authentication/murmle-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Audience Engagement
- Live Polling
- Quizzes
- Surveys
- Q&A
- Events
- Education
- MCP
---
