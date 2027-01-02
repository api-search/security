---
anonymous_access: true
api_key_in: []
api_specs:
- filename: olsig-io-fx-api-openapi.yml
  format: yaml
  label: Olsig Fx API
  slug: olsig-io-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olsig-io/openapi/olsig-io-fx-api-openapi.yml
- filename: olsig-io-health-api-openapi.yml
  format: yaml
  label: Olsig Health API
  slug: olsig-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olsig-io/openapi/olsig-io-health-api-openapi.yml
- filename: olsig-io-public-api-openapi.yml
  format: yaml
  label: Olsig Public API
  slug: olsig-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olsig-io/openapi/olsig-io-public-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Olsig Authentication
name_suffix: Authentication
oauth_flows: []
overview: Olsig declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Olsig
provider_slug: olsig-io
scheme_count: 1
schemes:
- description: Keyless public REST endpoints and a zero-auth MCP endpoint; the privacy policy states no accounts are required.
  name: anonymous
  type: none
slug: olsig-io-authentication
source_filename: olsig-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Olsig authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://olsig.io/openapi.json (no securitySchemes); https://olsig.io/llms-full.txt (Hosted Remote MCP Server (Zero-Auth, Read-Only)); https://olsig.io/privacy\nschemes:\n- type: none\n  name: anonymous\n  description: Keyless public REST endpoints and a zero-auth MCP endpoint; the privacy policy states no accounts are required.\ndocs: https://olsig.io/privacy\n"
source_yaml_url: https://artifacts.apis.io/olsig-io/authentication/olsig-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Prediction Markets
- Market Data
- Financial Data
- MCP
- Causal Graph
- Open Data
- South Korea
---
