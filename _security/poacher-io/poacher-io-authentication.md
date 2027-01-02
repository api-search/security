---
anonymous_access: false
api_key_in: []
api_specs:
- filename: poacher-io-channels-api-openapi.yml
  format: yaml
  label: Poacher Channels API
  slug: poacher-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-channels-api-openapi.yml
- filename: poacher-io-discover-api-openapi.yml
  format: yaml
  label: Poacher Discover API
  slug: poacher-io-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-discover-api-openapi.yml
- filename: poacher-io-edit-alerts-api-openapi.yml
  format: yaml
  label: Poacher Edit alerts API
  slug: poacher-io-edit-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-edit-alerts-api-openapi.yml
- filename: poacher-io-monitoring-api-openapi.yml
  format: yaml
  label: Poacher Monitoring API
  slug: poacher-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-monitoring-api-openapi.yml
- filename: poacher-io-one-off-checks-api-openapi.yml
  format: yaml
  label: Poacher One-off checks API
  slug: poacher-io-one-off-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-one-off-checks-api-openapi.yml
- filename: poacher-io-previews-api-openapi.yml
  format: yaml
  label: Poacher Previews API
  slug: poacher-io-previews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-previews-api-openapi.yml
- filename: poacher-io-read-your-account-api-openapi.yml
  format: yaml
  label: Poacher Read your account API
  slug: poacher-io-read-your-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-read-your-account-api-openapi.yml
- filename: poacher-io-sharing-api-openapi.yml
  format: yaml
  label: Poacher Sharing API
  slug: poacher-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poacher-io/openapi/poacher-io-sharing-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Poacher Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Poacher secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Poacher
provider_slug: poacher-io
scheme_count: 2
schemes:
- bearerFormat: Poacher scoped API key
  description: Create a short-lived key in Account → Developer access. Keep it out of URLs and browser-delivered code.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/poacher-io-openapi.yml
  type: http
- description: OAuth 2.1 with PKCE (S256). Public clients only; register dynamically or use a client ID metadata document. The access token is a scoped Poacher key.
  flows:
  - authorizationUrl: https://app.poacher.io/oauth/authorize
    flow: authorizationCode
    scopes: 7
    tokenUrl: https://app.poacher.io/api/oauth/token
  name: oauth2
  sources:
  - openapi/poacher-io-openapi.yml
  type: oauth2
slug: poacher-io-authentication
source_filename: poacher-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://app.poacher.io/developers/authorization.md\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Poacher scoped API key\n  description: Create a short-lived key in Account → Developer access. Keep it out of URLs and browser-delivered code.\n  sources:\n  - openapi/poacher-io-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.poacher.io/oauth/authorize\n    tokenUrl: https://app.poacher.io/api/oauth/token\n    scopes: 7\n  description: OAuth 2.1 with PKCE (S256). Public clients only; register dynamically or use a client ID metadata document. The access token is a scoped Poacher key.\n  sources:\n  - openapi/poacher-io-openapi.yml\ndocs: https://app.poacher.io/developers/authorization\nnotes: Scoped API keys (poacher_v1_...) are created short-lived\
  \ in Account -> Developer access. OAuth 2.1 authorization code with PKCE (S256), public clients only, dynamic client registration or client ID metadata document; refresh tokens rotate on each use (grant_type=refresh_token at /api/oauth/token). Authorization server metadata at https://app.poacher.io/.well-known/oauth-authorization-server.\n"
source_yaml_url: https://artifacts.apis.io/poacher-io/authentication/poacher-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Alerts
- Monitoring
- Notification
- Listings
- Marketplace
- MCP
- Web Scraping
---
