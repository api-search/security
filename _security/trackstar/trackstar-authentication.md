---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trackstar-auth-api-openapi.yml
  format: yaml
  label: Trackstar Auth API
  slug: trackstar-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-auth-api-openapi.yml
- filename: trackstar-carrier-api-openapi.yml
  format: yaml
  label: Trackstar Carrier API
  slug: trackstar-carrier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-carrier-api-openapi.yml
- filename: trackstar-cart-api-openapi.yml
  format: yaml
  label: Trackstar Cart API
  slug: trackstar-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-cart-api-openapi.yml
- filename: trackstar-erp-api-openapi.yml
  format: yaml
  label: Trackstar ERP API
  slug: trackstar-erp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-erp-api-openapi.yml
- filename: trackstar-events-api-openapi.yml
  format: yaml
  label: Trackstar Events API
  slug: trackstar-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-events-api-openapi.yml
- filename: trackstar-freight-api-openapi.yml
  format: yaml
  label: Trackstar Freight API
  slug: trackstar-freight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-freight-api-openapi.yml
- filename: trackstar-integration-requests-api-openapi.yml
  format: yaml
  label: Trackstar Integration Requests API
  slug: trackstar-integration-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-integration-requests-api-openapi.yml
- filename: trackstar-integrations-api-openapi.yml
  format: yaml
  label: Trackstar Integrations API
  slug: trackstar-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-integrations-api-openapi.yml
- filename: trackstar-sandbox-api-openapi.yml
  format: yaml
  label: Trackstar Sandbox API
  slug: trackstar-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-sandbox-api-openapi.yml
- filename: trackstar-schedules-api-openapi.yml
  format: yaml
  label: Trackstar Schedules API
  slug: trackstar-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-schedules-api-openapi.yml
- filename: trackstar-webhooks-api-openapi.yml
  format: yaml
  label: Trackstar Webhooks API
  slug: trackstar-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-webhooks-api-openapi.yml
- filename: trackstar-wms-api-openapi.yml
  format: yaml
  label: Trackstar Wms API
  slug: trackstar-wms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-wms-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Trackstar Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trackstar declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Trackstar
provider_slug: trackstar
scheme_count: 2
schemes:
- description: All Trackstar API requests require an API Key; manage keys in the dashboard (https://dashboard.trackstarhq.com/settings/api-keys).
  in: header
  name: x-trackstar-api-key
  required_on: every request
  type: apiKey
- description: Per-connection access token (a customer's integrated WMS, Cart, Carrier, or ERP), returned at the end of the Trackstar Link token exchange. Required on most endpoints.
  docs:
  - https://docs.trackstarhq.com/api-reference/mgmt/create-link-token.md
  - https://docs.trackstarhq.com/api-reference/mgmt/exchange-auth-code.md
  in: header
  name: x-trackstar-access-token
  obtained_via:
  - POST /link/token (create link token)
  - POST /link/exchange (exchange auth code)
  type: apiKey
slug: trackstar-authentication
source_filename: trackstar-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.trackstarhq.com/how-to-guides/about-the-api.md\ndocs: https://docs.trackstarhq.com/how-to-guides/about-the-api.md\nnote: The OpenAPI (openapi.json, 3.1.0) declares no securitySchemes; the profile below is read from the docs.\nschemes:\n- name: x-trackstar-api-key\n  type: apiKey\n  in: header\n  description: All Trackstar API requests require an API Key; manage keys in the dashboard (https://dashboard.trackstarhq.com/settings/api-keys).\n  required_on: every request\n- name: x-trackstar-access-token\n  type: apiKey\n  in: header\n  description: Per-connection access token (a customer's integrated WMS, Cart, Carrier, or ERP), returned at the end of the Trackstar Link token exchange. Required on most endpoints.\n  obtained_via:\n  - POST /link/token (create link token)\n  - POST /link/exchange (exchange auth code)\n  docs:\n  - https://docs.trackstarhq.com/api-reference/mgmt/create-link-token.md\n  - https://docs.trackstarhq.com/api-reference/mgmt/exchange-auth-code.md\n\
  non_interactive: true\n"
source_yaml_url: https://artifacts.apis.io/trackstar/authentication/trackstar-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Supply Chain
- Logistics
- Warehouse Management
- E-Commerce
- Shipping
- Unified API
- Integrations
---
