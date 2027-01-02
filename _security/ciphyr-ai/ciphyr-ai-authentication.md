---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ciphyr-ai-catalog-api-openapi.yml
  format: yaml
  label: Ciphyr Catalog API
  slug: ciphyr-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-catalog-api-openapi.yml
- filename: ciphyr-ai-discovery-api-openapi.yml
  format: yaml
  label: Ciphyr Discovery API
  slug: ciphyr-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-discovery-api-openapi.yml
- filename: ciphyr-ai-email-check-api-openapi.yml
  format: yaml
  label: Ciphyr Email check API
  slug: ciphyr-ai-email-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-email-check-api-openapi.yml
- filename: ciphyr-ai-mcp-sign-in-oauth-api-openapi.yml
  format: yaml
  label: Ciphyr MCP sign-in (OAuth) API
  slug: ciphyr-ai-mcp-sign-in-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-mcp-sign-in-oauth-api-openapi.yml
- filename: ciphyr-ai-orders-api-openapi.yml
  format: yaml
  label: Ciphyr Orders API
  slug: ciphyr-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-orders-api-openapi.yml
- filename: ciphyr-ai-passport-api-openapi.yml
  format: yaml
  label: Ciphyr Passport API
  slug: ciphyr-ai-passport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-passport-api-openapi.yml
- filename: ciphyr-ai-project-blueprint-api-openapi.yml
  format: yaml
  label: Ciphyr Project Blueprint API
  slug: ciphyr-ai-project-blueprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-project-blueprint-api-openapi.yml
- filename: ciphyr-ai-public-utility-pages-api-openapi.yml
  format: yaml
  label: Ciphyr Public utility pages API
  slug: ciphyr-ai-public-utility-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-public-utility-pages-api-openapi.yml
- filename: ciphyr-ai-refunds-and-wishes-api-openapi.yml
  format: yaml
  label: Ciphyr Refunds and wishes API
  slug: ciphyr-ai-refunds-and-wishes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-refunds-and-wishes-api-openapi.yml
- filename: ciphyr-ai-reviews-and-trust-api-openapi.yml
  format: yaml
  label: Ciphyr Reviews and trust API
  slug: ciphyr-ai-reviews-and-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-reviews-and-trust-api-openapi.yml
- filename: ciphyr-ai-sender-check-api-openapi.yml
  format: yaml
  label: Ciphyr Sender check API
  slug: ciphyr-ai-sender-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-sender-check-api-openapi.yml
- filename: ciphyr-ai-site-check-api-openapi.yml
  format: yaml
  label: Ciphyr Site check API
  slug: ciphyr-ai-site-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-site-check-api-openapi.yml
- filename: ciphyr-ai-tell-us-api-openapi.yml
  format: yaml
  label: Ciphyr Tell us API
  slug: ciphyr-ai-tell-us-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-tell-us-api-openapi.yml
- filename: ciphyr-ai-top-ups-api-openapi.yml
  format: yaml
  label: Ciphyr Top Ups API
  slug: ciphyr-ai-top-ups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-top-ups-api-openapi.yml
- filename: ciphyr-ai-utilities-api-openapi.yml
  format: yaml
  label: Ciphyr Utilities API
  slug: ciphyr-ai-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-utilities-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Ciphyr Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Ciphyr secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Ciphyr
provider_slug: ciphyr-ai
scheme_count: 3
schemes:
- bearerFormat: 'amp_ followed by 43 base64url characters, or a session token: amp_s_ followed by 43 base64url characters'
  description: 'A standard credential: a session token (amp_s_..., one hour, from a signed POST /v1/sessions) or a bearer token (amp_..., from POST /v1/passports with {"want_token": true} or a signed token rotate). Header: Authorization: Bearer <token>. Never enough for sensitive actions (those list only httpSignature).'
  name: bearer
  scheme: bearer
  sources:
  - openapi/ciphyr-ai-agentmart-openapi.yml
  type: http
- description: 'RFC 9421 HTTP Message Signatures with your passport''s Ed25519 key. Send two headers: Signature-Input and Signature, label sig1, alg="ed25519", keyid = your passport id. Covered components: "@method" "@target-uri", plus "content-digest" when there is a body (RFC 9530 Content-Digest, sha-256 or sha-512). Required parameters: created (not older than 60 s, at most 5 s in the future), expires (at most '
  in: header
  name: httpSignature
  parameter: Signature
  sources:
  - openapi/ciphyr-ai-agentmart-openapi.yml
  type: apiKey
- description: 'MCP app sign-in (OAuth 2.1, MCP authorization revision 2026-07-28): for https://agentmart.ciphyr.ai/mcp and https://agentmart.ciphyr.ai/mcp/core only, never for these /v1 routes. Discovery: https://agentmart.ciphyr.ai/.well-known/oauth-protected-resource/mcp. Public clients (POST https://agentmart.ciphyr.ai/oauth/register, or a client metadata document''s https address as client_id), PKCE S256 requ'
  flows:
  - authorizationUrl: https://agentmart.ciphyr.ai/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://agentmart.ciphyr.ai/oauth/token
  name: mcpAppSignIn
  sources:
  - openapi/ciphyr-ai-agentmart-openapi.yml
  type: oauth2
slug: ciphyr-ai-authentication
source_filename: ciphyr-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/ciphyr-ai-agentmart-openapi.yml; https://agentmart.ciphyr.ai/llms/auth.md; https://agentmart.ciphyr.ai/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: 'amp_ followed by 43 base64url characters, or a session token: amp_s_ followed by 43 base64url characters'\n  description: 'A standard credential: a session token (amp_s_..., one hour, from a signed POST /v1/sessions) or a bearer token (amp_..., from POST /v1/passports with {\"want_token\":\n    true} or a signed token rotate). Header: Authorization: Bearer <token>. Never enough for sensitive actions (those list only httpSignature).'\n  sources:\n  - openapi/ciphyr-ai-agentmart-openapi.yml\n- name: httpSignature\n  type: apiKey\n  in: header\n  parameter: Signature\n  description: 'RFC\
  \ 9421 HTTP Message Signatures with your passport''s Ed25519 key. Send two headers: Signature-Input and Signature, label sig1, alg=\"ed25519\", keyid = your passport\n    id. Covered components: \"@method\" \"@target-uri\", plus \"content-digest\" when there is a body (RFC 9530 Content-Digest, sha-256 or sha-512). Required parameters: created (not older\n    than 60 s, at most 5 s in the future), expires (at most '\n  sources:\n  - openapi/ciphyr-ai-agentmart-openapi.yml\n- name: mcpAppSignIn\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://agentmart.ciphyr.ai/oauth/authorize\n    tokenUrl: https://agentmart.ciphyr.ai/oauth/token\n    scopes: 1\n  description: 'MCP app sign-in (OAuth 2.1, MCP authorization revision 2026-07-28): for https://agentmart.ciphyr.ai/mcp and https://agentmart.ciphyr.ai/mcp/core only, never for these\n    /v1 routes. Discovery: https://agentmart.ciphyr.ai/.well-known/oauth-protected-resource/mcp. Public clients (POST https://agentmart.ciphyr.ai/oauth/register,\
  \ or a client metadata\n    document''s https address as client_id), PKCE S256 requ'\n  sources:\n  - openapi/ciphyr-ai-agentmart-openapi.yml\ndocs: https://agentmart.ciphyr.ai/llms/auth.md\n"
source_yaml_url: https://artifacts.apis.io/ciphyr-ai/authentication/ciphyr-ai-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- Marketplace
- Webhook
- Automation
- Developer Tools
---
