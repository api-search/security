---
anonymous_access: false
api_key_in: []
api_specs:
- filename: poisar-com-customer-intelligence-api-openapi.yml
  format: yaml
  label: Poisar Customer intelligence API
  slug: poisar-com-customer-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poisar-com/openapi/poisar-com-customer-intelligence-api-openapi.yml
- filename: poisar-com-public-discovery-api-openapi.yml
  format: yaml
  label: Poisar Public discovery API
  slug: poisar-com-public-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poisar-com/openapi/poisar-com-public-discovery-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Poisar Authentication
name_suffix: Authentication
oauth_flows: []
overview: Poisar secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Poisar
provider_slug: poisar-com
scheme_count: 1
schemes:
- bearerFormat: psr_live_…
  description: Create a key under Settings → Developer API. Send it in the Authorization header.
  name: customerApiKey
  scheme: bearer
  sources:
  - openapi/poisar-com-openapi.json
  type: http
slug: poisar-com-authentication
source_filename: poisar-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/poisar-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: customerApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: psr_live_…\n  description: Create a key under Settings → Developer API. Send it in the Authorization header.\n  sources:\n  - openapi/poisar-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/poisar-com/authentication/poisar-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Finance
- Market Data
- Research
- Trading
- Cryptocurrency
---
