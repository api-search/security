---
anonymous_access: false
api_key_in: []
api_specs:
- filename: afi-io-openapi-generated.yml
  format: yaml
  label: Afi Routing Engine API
  slug: afi-routing-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afi-io/openapi/_ae-authored/afi-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Afi Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Afi Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Afi Labs
provider_slug: afi-io
scheme_count: 1
schemes:
- description: Every request to the Afi Routing Engine API carries an access_token header (documented value YOUR_ACCESS_TOKEN) with Content-Type application/json.
  evidence: https://afi-labs.gitbook.io/afi-routing-engine/-LtOZ1a-Ritq-iWagVx-/vrp-endpoint/quickstart
  header: access_token
  in: header
  name: access_token
  type: apiKey
slug: afi-io-authentication
source_filename: afi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Afi Labs authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://afi-labs.gitbook.io/afi-routing-engine/-LtOZ1a-Ritq-iWagVx-/vrp-endpoint/quickstart\ndocs: https://afi-labs.gitbook.io/afi-routing-engine/-LtOZ1a-Ritq-iWagVx-/vrp-endpoint/quickstart\nschemes:\n- name: access_token\n  type: apiKey\n  in: header\n  header: access_token\n  description: Every request to the Afi Routing Engine API carries an access_token header (documented value YOUR_ACCESS_TOKEN) with Content-Type application/json.\n  evidence: https://afi-labs.gitbook.io/afi-routing-engine/-LtOZ1a-Ritq-iWagVx-/vrp-endpoint/quickstart\nkey_management:\n  url: https://dashboard.afi.io/\n  note: The quickstart states the dashboard at dashboard.afi.io \"allows you to add or revoke API keys and generate an automated postman collection\".\n  source: https://afi-labs.gitbook.io/afi-routing-engine/-LtOZ1a-Ritq-iWagVx-/vrp-endpoint/quickstart\nnote: The engine is installed on the customer's own infrastructure;\
  \ the documented host is https://routing-engine.afi.io.\n"
source_yaml_url: https://artifacts.apis.io/afi-io/authentication/afi-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Route Optimization
- Logistics
- Fleet Management
- Google Maps Platform
- Vehicle Routing
- Delivery Management
- Mapping
---
