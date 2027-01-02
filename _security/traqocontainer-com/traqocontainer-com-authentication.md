---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: traqocontainer-com-account-api-openapi.yml
  format: yaml
  label: Traqo Ocean Account API
  slug: traqocontainer-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-account-api-openapi.yml
- filename: traqocontainer-com-carriers-api-openapi.yml
  format: yaml
  label: Traqo Ocean Carriers API
  slug: traqocontainer-com-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-carriers-api-openapi.yml
- filename: traqocontainer-com-container-api-openapi.yml
  format: yaml
  label: Traqo Ocean Container API
  slug: traqocontainer-com-container-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-container-api-openapi.yml
- filename: traqocontainer-com-disruptions-api-openapi.yml
  format: yaml
  label: Traqo Ocean Disruptions API
  slug: traqocontainer-com-disruptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-disruptions-api-openapi.yml
- filename: traqocontainer-com-history-api-openapi.yml
  format: yaml
  label: Traqo Ocean History API
  slug: traqocontainer-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-history-api-openapi.yml
- filename: traqocontainer-com-info-api-openapi.yml
  format: yaml
  label: Traqo Ocean Info API
  slug: traqocontainer-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-info-api-openapi.yml
- filename: traqocontainer-com-oauth2-api-openapi.yml
  format: yaml
  label: Traqo Ocean Oauth2 API
  slug: traqocontainer-com-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-oauth2-api-openapi.yml
- filename: traqocontainer-com-ocean-api-openapi.yml
  format: yaml
  label: Traqo Ocean Ocean API
  slug: traqocontainer-com-ocean-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-ocean-api-openapi.yml
- filename: traqocontainer-com-ports-api-openapi.yml
  format: yaml
  label: Traqo Ocean Ports API
  slug: traqocontainer-com-ports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-ports-api-openapi.yml
- filename: traqocontainer-com-references-api-openapi.yml
  format: yaml
  label: Traqo Ocean References API
  slug: traqocontainer-com-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-references-api-openapi.yml
- filename: traqocontainer-com-route-api-openapi.yml
  format: yaml
  label: Traqo Ocean Route API
  slug: traqocontainer-com-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-route-api-openapi.yml
- filename: traqocontainer-com-sharing-api-openapi.yml
  format: yaml
  label: Traqo Ocean Sharing API
  slug: traqocontainer-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-sharing-api-openapi.yml
- filename: traqocontainer-com-shipments-api-openapi.yml
  format: yaml
  label: Traqo Ocean Shipments API
  slug: traqocontainer-com-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-shipments-api-openapi.yml
- filename: traqocontainer-com-vessels-api-openapi.yml
  format: yaml
  label: Traqo Ocean Vessels API
  slug: traqocontainer-com-vessels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-vessels-api-openapi.yml
- filename: traqocontainer-com-voyages-api-openapi.yml
  format: yaml
  label: Traqo Ocean Voyages API
  slug: traqocontainer-com-voyages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-voyages-api-openapi.yml
- filename: traqocontainer-com-reference-api-openapi.yml
  format: yaml
  label: Traqo Ocean Reference API
  slug: traqocontainer-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-reference-api-openapi.yml
- filename: traqocontainer-com-tracking-api-openapi.yml
  format: yaml
  label: Traqo Ocean Tracking API
  slug: traqocontainer-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-tracking-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 7
method: searched
name: Traqo Ocean Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Traqo Ocean secures its APIs with apiKey, http, and oauth2 across 7 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Traqo Ocean
provider_slug: traqocontainer-com
scheme_count: 7
schemes:
- description: 'Your API key as a Bearer token: `Authorization: Bearer YOUR_API_KEY`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/traqocontainer-com-openapi.yml
  type: http
- flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://traqocontainer.com/api/project44/api/v4/oauth2/token
  name: oAuth2
  sources:
  - openapi/traqocontainer-com-project44-openapi.yml
  type: oauth2
- description: 'Token route only: any user name, your API key as the password.'
  name: basicAuth
  scheme: basic
  sources:
  - openapi/traqocontainer-com-project44-openapi.yml
  type: http
- description: Your API key. If you do not have an API key - contact us to purchase a subscription.
  in: query
  name: api_key
  parameter: api_key
  sources:
  - openapi/traqocontainer-com-searates-openapi.yml
  type: apiKey
- description: Your API key. If you do not have an API key - contact us to purchase a subscription.
  in: header
  name: api_key_header
  parameter: X-API-KEY
  sources:
  - openapi/traqocontainer-com-searates-openapi.yml
  type: apiKey
- in: header
  name: Token
  parameter: X-Shipsgo-User-Token
  sources:
  - openapi/traqocontainer-com-shipsgo-openapi.yml
  type: apiKey
- description: Your Traqo API key.
  in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/traqocontainer-com-vizion-openapi.yml
  type: apiKey
slug: traqocontainer-com-authentication
source_filename: traqocontainer-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  - query\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your API key as a Bearer token: `Authorization: Bearer YOUR_API_KEY`.'\n  sources:\n  - openapi/traqocontainer-com-openapi.yml\n- name: oAuth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://traqocontainer.com/api/project44/api/v4/oauth2/token\n    scopes: 0\n  sources:\n  - openapi/traqocontainer-com-project44-openapi.yml\n- name: basicAuth\n  type: http\n  scheme: basic\n  description: 'Token route only: any user name, your API key as the password.'\n  sources:\n  - openapi/traqocontainer-com-project44-openapi.yml\n- name: api_key\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: Your API key. If you do not have an API key - contact us to purchase\n    a subscription.\n  sources:\n\
  \  - openapi/traqocontainer-com-searates-openapi.yml\n- name: api_key_header\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: Your API key. If you do not have an API key - contact us to purchase\n    a subscription.\n  sources:\n  - openapi/traqocontainer-com-searates-openapi.yml\n- name: Token\n  type: apiKey\n  in: header\n  parameter: X-Shipsgo-User-Token\n  sources:\n  - openapi/traqocontainer-com-shipsgo-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Your Traqo API key.\n  sources:\n  - openapi/traqocontainer-com-vizion-openapi.yml\ndocs: https://traqocontainer.com/developer\nderived_from: openapi/traqocontainer-com-openapi.yml, openapi/traqocontainer-com-project44-openapi.yml,\n  openapi/traqocontainer-com-searates-openapi.yml, openapi/traqocontainer-com-shipsgo-openapi.yml,\n  openapi/traqocontainer-com-vizion-openapi.yml\nsource: https://traqocontainer.com/developer\ndocs_notes:\n- 'v1 API: ''Authorization:\
  \ Bearer YOUR_API_KEY''; Developer mode must be enabled\n  on the account or the API answers 403 (''Developer mode not enabled — enable it\n  from your dashboard settings'').'\n- Keys are created in the dashboard (https://traqocontainer.com/dashboard/developer);\n  the docs say a leaked key should be deleted from the dashboard and a new one generated.\n- Sandbox at https://traqocontainer.com/api/v1/sandbox needs no key.\n- Compatibility layers (SeaRates, ShipsGo, project44, Vizion) reuse each vendor's\n  auth shape; the project44-compatible layer uses an OAuth client-credentials token\n  URL per its spec.\n- MCP server https://traqocontainer.com/api/mcp uses sign-in (OAuth) with no API key;\n  docs say the app 'can read your account and nothing else'.\n"
source_yaml_url: https://artifacts.apis.io/traqocontainer-com/authentication/traqocontainer-com-authentication.yml
summary_line: apiKey/http/oauth2 · 7 schemes
tags:
- Company
- Container Tracking
- Ocean Freight
- Logistics
- Shipping
- Bill of Lading
- Supply Chain Visibility
- Webhook
---
