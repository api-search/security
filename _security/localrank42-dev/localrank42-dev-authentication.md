---
anonymous_access: false
api_key_in: []
api_specs:
- filename: localrank42-dev-a2a-api-openapi.yml
  format: yaml
  label: localrank42 A2a API
  slug: localrank42-dev-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localrank42-dev/openapi/localrank42-dev-a2a-api-openapi.yml
- filename: localrank42-dev-account-api-openapi.yml
  format: yaml
  label: localrank42 Account API
  slug: localrank42-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localrank42-dev/openapi/localrank42-dev-account-api-openapi.yml
- filename: localrank42-dev-answers-api-openapi.yml
  format: yaml
  label: localrank42 Answers API
  slug: localrank42-dev-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localrank42-dev/openapi/localrank42-dev-answers-api-openapi.yml
- filename: localrank42-dev-pricing-api-openapi.yml
  format: yaml
  label: localrank42 Pricing API
  slug: localrank42-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localrank42-dev/openapi/localrank42-dev-pricing-api-openapi.yml
auth_types: []
description: 'REST calls authenticate with a localrank42 API key (prefix lr42_) sent as ''Authorization: Bearer <key>''. Keys are self-serve via POST /v1/auth/register or https://localrank42.dev/signup and are shown exactly once. The remote MCP endpoint and A2A door also accept OAuth 2.1 authorization code with PKCE S256 and dynamic client registration against localrank42''s own authorization server.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: localrank42 Authentication
name_suffix: Authentication
oauth_flows: []
overview: localrank42 declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: localrank42
provider_slug: localrank42-dev
scheme_count: 2
schemes:
- bearerFormat: lr42_ API key
  evidence: 'A localrank42 API key, sent as ''Authorization: Bearer <key>''.'
  how_to_obtain: POST /v1/auth/register or https://localrank42.dev/signup; the key is shown exactly once and stored only as a hash.
  name: apiKey
  scheme: bearer
  source: https://localrank42.dev/openapi.json
  type: http
- applies_to:
  - https://localrank42.dev/mcp
  - https://localrank42.dev/a2a
  evidence: Remote MCP (Streamable HTTP) ... Protected by OAuth 2.1 with dynamic client registration
  flows:
    authorizationCode:
      authorizationUrl: https://localrank42.dev/oauth/authorize
      pkce: S256
      registrationUrl: https://localrank42.dev/oauth/register
      scopes:
        localrank42: Buy local answers with the connected account's prepaid credits.
      tokenUrl: https://localrank42.dev/oauth/token
  name: localrank42_oauth
  source: https://localrank42.dev/llms.txt
  type: oauth2
slug: localrank42-dev-authentication
source_filename: localrank42-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://localrank42.dev/openapi.json
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://localrank42.dev/openapi.json\nsources:\n- https://localrank42.dev/openapi.json\n- https://localrank42.dev/llms.txt\n- https://localrank42.dev/auth.md\n- https://localrank42.dev/.well-known/oauth-authorization-server\n- https://localrank42.dev/signup\ndescription: 'REST calls authenticate with a localrank42 API key (prefix lr42_) sent as ''Authorization: Bearer <key>''. Keys are self-serve via POST /v1/auth/register or https://localrank42.dev/signup and are shown exactly once. The remote MCP endpoint and A2A door also accept OAuth 2.1 authorization code with PKCE S256 and dynamic client registration against localrank42''s own authorization server.'\nschemes:\n- type: http\n  scheme: bearer\n  name: apiKey\n  bearerFormat: lr42_ API key\n  evidence: 'A localrank42 API key, sent as ''Authorization: Bearer <key>''.'\n  source: https://localrank42.dev/openapi.json\n  how_to_obtain: POST /v1/auth/register or https://localrank42.dev/signup;\
  \ the key is shown exactly once and stored only as a hash.\n- type: oauth2\n  name: localrank42_oauth\n  flows:\n    authorizationCode:\n      authorizationUrl: https://localrank42.dev/oauth/authorize\n      tokenUrl: https://localrank42.dev/oauth/token\n      registrationUrl: https://localrank42.dev/oauth/register\n      pkce: S256\n      scopes:\n        localrank42: Buy local answers with the connected account's prepaid credits.\n  evidence: Remote MCP (Streamable HTTP) ... Protected by OAuth 2.1 with dynamic client registration\n  source: https://localrank42.dev/llms.txt\n  applies_to:\n  - https://localrank42.dev/mcp\n  - https://localrank42.dev/a2a\ndocs: https://localrank42.dev/auth.md\n"
source_yaml_url: https://artifacts.apis.io/localrank42-dev/authentication/localrank42-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Visibility
- Generative Engine Optimization
- Local SEO
- Marketing
- Competitor Analysis
- MCP
- A2A
---
