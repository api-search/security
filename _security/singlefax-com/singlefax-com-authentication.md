---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: singlefax-com-catalog-api-openapi.yml
  format: yaml
  label: SingleFax Catalog API
  slug: singlefax-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-catalog-api-openapi.yml
- filename: singlefax-com-commerce-api-openapi.yml
  format: yaml
  label: SingleFax Commerce API
  slug: singlefax-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-commerce-api-openapi.yml
- filename: singlefax-com-credits-api-openapi.yml
  format: yaml
  label: SingleFax Credits API
  slug: singlefax-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-credits-api-openapi.yml
- filename: singlefax-com-faxes-api-openapi.yml
  format: yaml
  label: SingleFax Faxes API
  slug: singlefax-com-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-faxes-api-openapi.yml
- filename: singlefax-com-inbox-api-openapi.yml
  format: yaml
  label: SingleFax Inbox API
  slug: singlefax-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-inbox-api-openapi.yml
- filename: singlefax-com-machine-api-openapi.yml
  format: yaml
  label: SingleFax Machine API
  slug: singlefax-com-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-machine-api-openapi.yml
- filename: singlefax-com-numbers-api-openapi.yml
  format: yaml
  label: SingleFax Numbers API
  slug: singlefax-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-numbers-api-openapi.yml
- filename: singlefax-com-uploads-api-openapi.yml
  format: yaml
  label: SingleFax Uploads API
  slug: singlefax-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-uploads-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SingleFax Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: SingleFax secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: SingleFax
provider_slug: singlefax-com
scheme_count: 3
schemes:
- description: 'API key: `Authorization: Bearer sf_live_…` or `sf_test_…`. Same credential as bearerAuth. Create keys at /dashboard/api-keys.'
  in: header
  name: apiKey
  parameter: Authorization
  sources:
  - openapi/singlefax-com-openapi.yml
  type: apiKey
- description: 'API key: `Authorization: Bearer sf_live_…` or `sf_test_…`. Create keys at /dashboard/api-keys. Scopes: fax:read, fax:send, inbox:read, credits:read.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/singlefax-com-openapi.yml
  type: http
- description: 'OAuth 2.1 (PKCE + DCR) for MCP. Resource https://singlefax.com/mcp. Discovery: /.well-known/oauth-protected-resource'
  flows:
  - authorizationUrl: https://api.singlefax.com/api/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 10
    tokenUrl: https://api.singlefax.com/api/auth/oauth2/token
  name: oauth2
  sources:
  - openapi/singlefax-com-openapi.yml
  type: oauth2
slug: singlefax-com-authentication
source_filename: singlefax-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://singlefax.com/auth.md\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'API key: `Authorization: Bearer sf_live_…` or `sf_test_…`. Same credential as bearerAuth. Create\n    keys at /dashboard/api-keys.'\n  sources:\n  - openapi/singlefax-com-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key: `Authorization: Bearer sf_live_…` or `sf_test_…`. Create keys at /dashboard/api-keys. Scopes:\n    fax:read, fax:send, inbox:read, credits:read.'\n  sources:\n  - openapi/singlefax-com-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.singlefax.com/api/auth/oauth2/authorize\n    tokenUrl: https://api.singlefax.com/api/auth/oauth2/token\n    scopes: 10\n\
  \  description: 'OAuth 2.1 (PKCE + DCR) for MCP. Resource https://singlefax.com/mcp. Discovery: /.well-known/oauth-protected-resource'\n  sources:\n  - openapi/singlefax-com-openapi.yml\ndocs: https://singlefax.com/auth\nderived_from: openapi/singlefax-com-openapi.yml\ndocumented_paths:\n- path: A. MCP OAuth (chat apps)\n  summary: OAuth 2.1 authorization code + PKCE S256 with dynamic client registration (POST {issuer}/oauth2/register,\n    token_endpoint_auth_method=none for public clients); issuer https://api.singlefax.com/api/auth; resource https://singlefax.com/mcp.\n- path: A2. A2A\n  summary: Same OAuth server, scopes and tokens as Path A; DPoP-bound tokens are not accepted on /a2a.\n- path: Auth.md agent registration\n  summary: Owner-issued enrollment token (expires after ten minutes, one agent) then service_auth or anonymous registration\n    and a claim-token grant (urn:workos:agent-auth:grant-type:claim); tokens last at most one hour; refresh via\n    jwt-bearer assertion.\n\
  - path: B. API key (backends and CLI)\n  summary: 'Authorization: Bearer sf_live_… key created at https://singlefax.com/dashboard/api-keys; prepaid credits.'\n- path: C. Better Auth delegated host/agent JWTs\n  summary: Host and agent JWTs with device approval; agent-configuration at https://api.singlefax.com/.well-known/agent-configuration.\n- path: Machine payments (not OAuth)\n  summary: MPP HTTP 402 on POST /api/v1/machine/faxes with Stripe Shared Payment Token or Tempo USDC; no account\n    credential.\ndiscovery:\n- https://singlefax.com/.well-known/oauth-protected-resource\n- https://singlefax.com/.well-known/oauth-protected-resource/mcp\n- https://singlefax.com/.well-known/oauth-authorization-server\n- https://singlefax.com/.well-known/oauth-authorization-server/api/auth\nkey_prefixes:\n  live: sf_live_\n  test: sf_test_\n"
source_yaml_url: https://artifacts.apis.io/singlefax-com/authentication/singlefax-com-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Fax
- Online Fax
- Communications
- Documents
- Payments
- MCP
- AI Agents
---
