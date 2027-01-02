---
anonymous_access: false
api_key_in: []
api_specs:
- filename: normato-io-account-api-openapi.yml
  format: yaml
  label: Normato Account API
  slug: normato-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-account-api-openapi.yml
- filename: normato-io-billing-api-openapi.yml
  format: yaml
  label: Normato Billing API
  slug: normato-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-billing-api-openapi.yml
- filename: normato-io-catalog-api-openapi.yml
  format: yaml
  label: Normato Catalog API
  slug: normato-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-catalog-api-openapi.yml
- filename: normato-io-econ-api-openapi.yml
  format: yaml
  label: Normato Econ API
  slug: normato-io-econ-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-econ-api-openapi.yml
- filename: normato-io-fiscal-api-openapi.yml
  format: yaml
  label: Normato Fiscal API
  slug: normato-io-fiscal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-fiscal-api-openapi.yml
- filename: normato-io-geo-api-openapi.yml
  format: yaml
  label: Normato Geo API
  slug: normato-io-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-geo-api-openapi.yml
- filename: normato-io-leis-api-openapi.yml
  format: yaml
  label: Normato Leis API
  slug: normato-io-leis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-leis-api-openapi.yml
- filename: normato-io-mcp-api-openapi.yml
  format: yaml
  label: Normato MCP API
  slug: normato-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-mcp-api-openapi.yml
- filename: normato-io-mercado-api-openapi.yml
  format: yaml
  label: Normato Mercado API
  slug: normato-io-mercado-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-mercado-api-openapi.yml
- filename: normato-io-pj-api-openapi.yml
  format: yaml
  label: Normato Pj API
  slug: normato-io-pj-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-pj-api-openapi.yml
- filename: normato-io-privacidade-api-openapi.yml
  format: yaml
  label: Normato Privacidade API
  slug: normato-io-privacidade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-privacidade-api-openapi.yml
- filename: normato-io-radar-api-openapi.yml
  format: yaml
  label: Normato Radar API
  slug: normato-io-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-radar-api-openapi.yml
- filename: normato-io-sandbox-api-openapi.yml
  format: yaml
  label: Normato Sandbox API
  slug: normato-io-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-sandbox-api-openapi.yml
- filename: normato-io-support-api-openapi.yml
  format: yaml
  label: Normato Support API
  slug: normato-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-support-api-openapi.yml
- filename: normato-io-sync-api-openapi.yml
  format: yaml
  label: Normato Sync API
  slug: normato-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-sync-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Normato Authentication
name_suffix: Authentication
oauth_flows: []
overview: Normato secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Normato
provider_slug: normato-io
scheme_count: 1
schemes:
- bearerFormat: API Key (live_* ou sbx_*)
  header: 'Authorization: Bearer <key>'
  key_prefixes:
    live_: production (api.normato.io, mcp.normato.io)
    sbx_: sandbox (sandbox.normato.io)
  name: BearerApiKey
  rules:
  - Keys in querystring (?api_key=) or URL path (/mcp/<key>) are rejected with 400 AUTH_LOCATION_FORBIDDEN
  - sbx_* keys on production or live_* keys on sandbox are rejected with 403 LICENSE_SCOPE
  - 'Authenticated routes answer Cache-Control: private, no-store, max-age=0 and Vary: Authorization'
  scheme: bearer
  scopes_documented:
  - catalog:read
  - pj.ficha:read
  - radar.kyb:read
  - geo.cep:read
  - geo.mapas:read
  - fiscal.simples:read
  - fiscal.reforma:read
  - mcp:invoke
  - billing.topup:write
  sources:
  - openapi/normato-io-openapi.yml
  type: http
slug: normato-io-authentication
source_filename: normato-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.normato.io/docs\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: API Key (live_* ou sbx_*)\n  sources:\n  - openapi/normato-io-openapi.yml\n  header: 'Authorization: Bearer <key>'\n  key_prefixes:\n    live_: production (api.normato.io, mcp.normato.io)\n    sbx_: sandbox (sandbox.normato.io)\n  rules:\n  - Keys in querystring (?api_key=) or URL path (/mcp/<key>) are rejected with 400 AUTH_LOCATION_FORBIDDEN\n  - sbx_* keys on production or live_* keys on sandbox are rejected with 403 LICENSE_SCOPE\n  - 'Authenticated routes answer Cache-Control: private, no-store, max-age=0 and Vary: Authorization'\n  scopes_documented:\n  - catalog:read\n  - pj.ficha:read\n  - radar.kyb:read\n  - geo.cep:read\n  - geo.mapas:read\n  - fiscal.simples:read\n  - fiscal.reforma:read\n  - mcp:invoke\n  - billing.topup:write\ndocs: https://docs.normato.io/seguranca\nnote:\
  \ Scopes are named per operation on the docs reference page; the OpenAPI declares only an http bearer scheme\n  (no oauth2), so no OAuth scopes artifact is written.\n"
source_yaml_url: https://artifacts.apis.io/normato-io/authentication/normato-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Brazil
- Public Data
- Company Data
- KYB
- Tax
- Compliance
- Geolocation
- MCP
- Government Data
---
