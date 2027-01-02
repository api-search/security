---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hashiq-io-called-it-api-openapi.yml
  format: yaml
  label: HashIQ Called It API
  slug: hashiq-io-called-it-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-called-it-api-openapi.yml
- filename: hashiq-io-explain-api-openapi.yml
  format: yaml
  label: HashIQ Explain API
  slug: hashiq-io-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-explain-api-openapi.yml
- filename: hashiq-io-lookup-api-openapi.yml
  format: yaml
  label: HashIQ Lookup API
  slug: hashiq-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-lookup-api-openapi.yml
- filename: hashiq-io-mcp-api-openapi.yml
  format: yaml
  label: HashIQ MCP API
  slug: hashiq-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-mcp-api-openapi.yml
- filename: hashiq-io-me-api-openapi.yml
  format: yaml
  label: HashIQ Me API
  slug: hashiq-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-me-api-openapi.yml
- filename: hashiq-io-products-api-openapi.yml
  format: yaml
  label: HashIQ Products API
  slug: hashiq-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-products-api-openapi.yml
- filename: hashiq-io-radar-api-openapi.yml
  format: yaml
  label: HashIQ Radar API
  slug: hashiq-io-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-radar-api-openapi.yml
- filename: hashiq-io-score-api-openapi.yml
  format: yaml
  label: HashIQ Score API
  slug: hashiq-io-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-score-api-openapi.yml
- filename: hashiq-io-shop-api-openapi.yml
  format: yaml
  label: HashIQ Shop API
  slug: hashiq-io-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-shop-api-openapi.yml
- filename: hashiq-io-top-api-openapi.yml
  format: yaml
  label: HashIQ Top API
  slug: hashiq-io-top-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-top-api-openapi.yml
- filename: hashiq-io-verdict-api-openapi.yml
  format: yaml
  label: HashIQ Verdict API
  slug: hashiq-io-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-verdict-api-openapi.yml
- filename: hashiq-io-watchlist-api-openapi.yml
  format: yaml
  label: HashIQ Watchlist API
  slug: hashiq-io-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-watchlist-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: HashIQ Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: HashIQ secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: HashIQ
provider_slug: hashiq-io
scheme_count: 2
schemes:
- description: A HashIQ API key from https://hashiq.io/account/api
  name: bearer
  scheme: bearer
  sources:
  - openapi/hashiq-io-openapi.yml
  type: http
- description: 'For apps acting for a user: PKCE (S256) is required; clients register at the registration endpoint (RFC 7591).'
  flows:
  - authorizationUrl: https://hashiq.io/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://hashiq.io/oauth/token
  name: oauth
  sources:
  - openapi/hashiq-io-openapi.yml
  type: oauth2
slug: hashiq-io-authentication
source_filename: hashiq-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://hashiq.io/llms-full.txt\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A HashIQ API key from https://hashiq.io/account/api\n  sources:\n  - openapi/hashiq-io-openapi.yml\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://hashiq.io/oauth/authorize\n    tokenUrl: https://hashiq.io/oauth/token\n    scopes: 1\n  description: 'For apps acting for a user: PKCE (S256) is required; clients register at the registration endpoint (RFC 7591).'\n  sources:\n  - openapi/hashiq-io-openapi.yml\ndocs: https://hashiq.io/api#connect\nnotes:\n- 'REST and MCP both take ''Authorization: Bearer <key>'' -- an API key created at https://hashiq.io/account/api or an OAuth access token (llms-full.txt, REST API section).'\n- OAuth 2.1 with PKCE (S256 only) and dynamic client registration\
  \ (RFC 7591) at https://hashiq.io/oauth/register; authorization server metadata at https://hashiq.io/.well-known/oauth-authorization-server (probed 200); protected resource metadata at https://hashiq.io/.well-known/oauth-protected-resource (probed 200, resource https://hashiq.io/mcp).\n- Grant types authorization_code and refresh_token; scopes_supported hashiq, offline_access; revocation endpoint https://hashiq.io/oauth/revoke (from AS metadata).\n- 401 responses carry WWW-Authenticate saying where to sign in (llms-full.txt Rules).\n"
source_yaml_url: https://artifacts.apis.io/hashiq-io/authentication/hashiq-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- TikTok Shop
- E-Commerce
- Affiliate Marketing
- Product Research
- Creator Economy
- Analytics
- MCP
---
