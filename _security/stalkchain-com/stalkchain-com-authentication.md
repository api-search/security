---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stalkchain-com-openapi.yml
  format: yaml
  label: StalkChain Data API
  slug: stalkchain-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: StalkChain Authentication
name_suffix: Authentication
oauth_flows: []
overview: StalkChain secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: StalkChain
provider_slug: stalkchain-com
scheme_count: 1
schemes:
- description: API key from the dashboard (sc_...) or an OAuth access token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/stalkchain-com-openapi.yml
  type: http
slug: stalkchain-com-authentication
source_filename: stalkchain-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/stalkchain-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key from the dashboard (sc_...) or an OAuth access token.\n  sources:\n  - openapi/stalkchain-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/stalkchain-com/authentication/stalkchain-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Cryptocurrency
- Data
- Artificial Intelligence
- Blockchain
- Analytics
---
