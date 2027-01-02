---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fchq-io-creators-api-openapi.yml
  format: yaml
  label: FCHQ Creators API
  slug: fchq-io-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-creators-api-openapi.yml
- filename: fchq-io-discover-api-openapi.yml
  format: yaml
  label: FCHQ Discover API
  slug: fchq-io-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-discover-api-openapi.yml
- filename: fchq-io-fortnite-api-openapi.yml
  format: yaml
  label: FCHQ Fortnite API
  slug: fchq-io-fortnite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-fortnite-api-openapi.yml
- filename: fchq-io-genres-api-openapi.yml
  format: yaml
  label: FCHQ Genres API
  slug: fchq-io-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-genres-api-openapi.yml
- filename: fchq-io-maps-api-openapi.yml
  format: yaml
  label: FCHQ Maps API
  slug: fchq-io-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-maps-api-openapi.yml
- filename: fchq-io-meta-api-openapi.yml
  format: yaml
  label: FCHQ Meta API
  slug: fchq-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-meta-api-openapi.yml
- filename: fchq-io-search-api-openapi.yml
  format: yaml
  label: FCHQ Search API
  slug: fchq-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-search-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FCHQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: FCHQ secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FCHQ
provider_slug: fchq-io
scheme_count: 2
schemes:
- description: 'Send your API key as a Bearer token: Authorization: Bearer fchq_live_...'
  key_prefix: fchq_live_
  name: bearerAuth
  obtain: 'Free key: FCHQ account with a linked Epic account and acceptance of the Data API Terms, generated at https://fchq.io/account/api. Creator, Brand and Enterprise granted on request.'
  rotation: If a key leaks, regenerate it from the dashboard, which immediately invalidates the old one.
  scheme: bearer
  sources:
  - openapi/fchq-io-openapi.yml
  type: http
- applies_to: https://mcp.fchq.io/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://fchq.io/api/oauth/authorize
      scopes:
        fchq.read: Read FCHQ data
      tokenUrl: https://fchq.io/api/oauth/token
  name: mcpOAuth
  note: MCP tools also work anonymously on a shared daily allowance.
  optional: true
  pkce: S256
  sources:
  - well-known/fchq-io-mcp-oauth-authorization-server.json
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: fchq-io-authentication
source_filename: fchq-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://fchq.io/docs/api\n- openapi/fchq-io-openapi.yml\n- https://mcp.fchq.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Send your API key as a Bearer token: Authorization: Bearer fchq_live_...'\n  sources:\n  - openapi/fchq-io-openapi.yml\n  key_prefix: fchq_live_\n  obtain: 'Free key: FCHQ account with a linked Epic account and acceptance of the Data API Terms, generated at https://fchq.io/account/api. Creator, Brand and Enterprise granted on request.'\n  rotation: If a key leaks, regenerate it from the dashboard, which immediately invalidates the old one.\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://mcp.fchq.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://fchq.io/api/oauth/authorize\n      tokenUrl: https://fchq.io/api/oauth/token\n      scopes:\n        fchq.read:\
  \ Read FCHQ data\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  optional: true\n  note: MCP tools also work anonymously on a shared daily allowance.\n  sources:\n  - well-known/fchq-io-mcp-oauth-authorization-server.json\ndocs: https://fchq.io/docs/api\n"
source_yaml_url: https://artifacts.apis.io/fchq-io/authentication/fchq-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Gaming
- Fortnite
- Analytics
- Game Data
- MCP
- Creators
- Metrics
---
