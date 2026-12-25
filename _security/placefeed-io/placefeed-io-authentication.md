---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: placefeed-io-account-api-openapi.yml
  format: yaml
  label: Placefeed Account API
  slug: placefeed-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placefeed-io/openapi/placefeed-io-account-api-openapi.yml
- filename: placefeed-io-billing-api-openapi.yml
  format: yaml
  label: Placefeed Billing API
  slug: placefeed-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placefeed-io/openapi/placefeed-io-billing-api-openapi.yml
- filename: placefeed-io-jobs-api-openapi.yml
  format: yaml
  label: Placefeed Jobs API
  slug: placefeed-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placefeed-io/openapi/placefeed-io-jobs-api-openapi.yml
- filename: placefeed-io-places-api-openapi.yml
  format: yaml
  label: Placefeed Places API
  slug: placefeed-io-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placefeed-io/openapi/placefeed-io-places-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Placefeed Authentication
name_suffix: Authentication
oauth_flows: []
overview: Placefeed secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Placefeed
provider_slug: placefeed-io
scheme_count: 2
schemes:
- description: '`Authorization: Bearer pf_live_...`'
  name: bearer
  scheme: bearer
  sources:
  - openapi/placefeed-io-openapi.yml
  type: http
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/placefeed-io-openapi.yml
  type: apiKey
slug: placefeed-io-authentication
source_filename: placefeed-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://placefeed.io/openapi.json\ndocs: https://placefeed.io/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  key_prefix: pf_live_\n  docs_text: \"Send your key with every call, either as `Authorization: Bearer pf_live_...` or in an `X-API-Key` header. Keys are created, named and deleted in the dashboard. A deleted key stops working at once.\"\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: '`Authorization: Bearer pf_live_...`'\n  sources:\n  - openapi/placefeed-io-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/placefeed-io-openapi.yml\nkey_management:\n  issuance: Keys are created, named and deleted in the dashboard (https://placefeed.io/dashboard#keys).\n  revocation: A deleted key stops working at once.\n  rotation_operation: rotate_key_v1_account_rotate_key_post\nmcp:\n  endpoint: https://api.placefeed.io/mcp\n\
  \  methods:\n  - \"API key in the Authorization header (Bearer)\"\n  - \"Browser sign-in for assistants that support it (e.g. Claude custom connectors): 'Your browser opens, you sign in to Placefeed and allow the connection. You can disconnect an app at any time in your dashboard.'\"\n  source: https://placefeed.io/integrations\n  note: The sign-in flow is described on the integrations page; the OpenAPI declares no oauth2 scheme and no scopes are documented.\n"
source_yaml_url: https://artifacts.apis.io/placefeed-io/authentication/placefeed-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Local Business Data
- Places
- Lead Generation
- Business Listings
- MCP
- Geolocation
---
