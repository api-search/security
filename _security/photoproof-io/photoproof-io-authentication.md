---
anonymous_access: true
api_key_in: []
api_specs:
- filename: photoproof-io-devices-api-openapi.yml
  format: yaml
  label: photoproof.io Devices API
  slug: photoproof-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-devices-api-openapi.yml
- filename: photoproof-io-events-api-openapi.yml
  format: yaml
  label: photoproof.io Events API
  slug: photoproof-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-events-api-openapi.yml
- filename: photoproof-io-galleries-api-openapi.yml
  format: yaml
  label: photoproof.io Galleries API
  slug: photoproof-io-galleries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-galleries-api-openapi.yml
- filename: photoproof-io-health-api-openapi.yml
  format: yaml
  label: photoproof.io Health API
  slug: photoproof-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-health-api-openapi.yml
- filename: photoproof-io-hooks-api-openapi.yml
  format: yaml
  label: photoproof.io Hooks API
  slug: photoproof-io-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-hooks-api-openapi.yml
- filename: photoproof-io-license-api-openapi.yml
  format: yaml
  label: photoproof.io License API
  slug: photoproof-io-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-license-api-openapi.yml
- filename: photoproof-io-me-api-openapi.yml
  format: yaml
  label: photoproof.io Me API
  slug: photoproof-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-me-api-openapi.yml
- filename: photoproof-io-pages-api-openapi.yml
  format: yaml
  label: photoproof.io Pages API
  slug: photoproof-io-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-pages-api-openapi.yml
- filename: photoproof-io-plans-api-openapi.yml
  format: yaml
  label: photoproof.io Plans API
  slug: photoproof-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-plans-api-openapi.yml
- filename: photoproof-io-search-api-openapi.yml
  format: yaml
  label: photoproof.io Search API
  slug: photoproof-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-search-api-openapi.yml
- filename: photoproof-io-updates-api-openapi.yml
  format: yaml
  label: photoproof.io Updates API
  slug: photoproof-io-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproof-io/openapi/photoproof-io-updates-api-openapi.yml
auth_types:
- http
- oauth2
- none
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: photoproof.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: photoproof.io secures its APIs with http, oauth2, and none across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: photoproof.io
provider_slug: photoproof-io
scheme_count: 3
schemes:
- description: Personal API token (ppk_...). Create one in the dashboard under Settings → Lightroom & API. It reaches only the creating account's own galleries.
  name: personalToken
  note: 'Personal token starts with ppk_, shown once, stored only as a hash, up to 10 active tokens; sent as Authorization: Bearer. Cookies are never accepted on these endpoints.'
  scheme: bearer
  sources:
  - openapi/photoproof-io-openapi.yml
  type: http
- applies_to: https://photoproof.io/mcp
  authorization_url: https://photoproof.io/oauth/authorize
  flows:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  pkce: S256
  registration_url: https://photoproof.io/oauth/register
  revocation_url: https://photoproof.io/oauth/token
  scopes:
  - galleries:read
  - galleries:write
  sources:
  - https://photoproof.io/auth.md
  - https://photoproof.io/.well-known/oauth-authorization-server
  token_lifetime: Access tokens last one hour.
  token_url: https://photoproof.io/oauth/token
  type: oauth2
- description: Public read-only endpoints (plans, pages, search, health) need no credentials.
  name: none
  sources:
  - https://photoproof.io/developers
  type: none
slug: photoproof-io-authentication
source_filename: photoproof-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://photoproof.io/auth.md\n- https://photoproof.io/developers\n- openapi/photoproof-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  - none\nschemes:\n- name: personalToken\n  type: http\n  scheme: bearer\n  description: Personal API token (ppk_...). Create one in the dashboard under Settings → Lightroom & API. It reaches only the creating account's own galleries.\n  sources:\n  - openapi/photoproof-io-openapi.yml\n  note: 'Personal token starts with ppk_, shown once, stored only as a hash, up to 10 active tokens; sent as Authorization: Bearer. Cookies are never accepted on these endpoints.'\n- name: mcpOAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_url: https://photoproof.io/oauth/authorize\n  token_url: https://photoproof.io/oauth/token\n  registration_url: https://photoproof.io/oauth/register\n  revocation_url: https://photoproof.io/oauth/token\n\
  \  scopes:\n  - galleries:read\n  - galleries:write\n  token_lifetime: Access tokens last one hour.\n  applies_to: https://photoproof.io/mcp\n  sources:\n  - https://photoproof.io/auth.md\n  - https://photoproof.io/.well-known/oauth-authorization-server\n- name: none\n  type: none\n  description: Public read-only endpoints (plans, pages, search, health) need no credentials.\n  sources:\n  - https://photoproof.io/developers\ndocs: https://photoproof.io/auth.md\n"
source_yaml_url: https://artifacts.apis.io/photoproof-io/authentication/photoproof-io-authentication.yml
summary_line: http/oauth2/none · 3 schemes
tags:
- Company
- Photography
- Photo Proofing
- Client Galleries
- MCP
- OAuth
- Webhook
- Software-as-a-Service
---
