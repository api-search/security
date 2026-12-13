---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: powerexpertindia-com-calculation-api-openapi.yml
  format: yaml
  label: Power Expert India Calculation API
  slug: powerexpertindia-com-calculation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerexpertindia-com/openapi/powerexpertindia-com-calculation-api-openapi.yml
- filename: powerexpertindia-com-catalogue-api-openapi.yml
  format: yaml
  label: Power Expert India Catalogue API
  slug: powerexpertindia-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerexpertindia-com/openapi/powerexpertindia-com-catalogue-api-openapi.yml
- filename: powerexpertindia-com-evidence-api-openapi.yml
  format: yaml
  label: Power Expert India Evidence API
  slug: powerexpertindia-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerexpertindia-com/openapi/powerexpertindia-com-evidence-api-openapi.yml
- filename: powerexpertindia-com-service-api-openapi.yml
  format: yaml
  label: Power Expert India Service API
  slug: powerexpertindia-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerexpertindia-com/openapi/powerexpertindia-com-service-api-openapi.yml
- filename: powerexpertindia-com-solar-savings-api-openapi.yml
  format: yaml
  label: Power Expert India Solar Savings API
  slug: powerexpertindia-com-solar-savings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerexpertindia-com/openapi/powerexpertindia-com-solar-savings-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Power Expert India Authentication
name_suffix: Authentication
oauth_flows: []
overview: Power Expert India secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Power Expert India
provider_slug: powerexpertindia-com
scheme_count: 2
schemes:
- description: Dedicated PEI client key. Never place it in a URL or query string.
  in: header
  name: XApiKey
  parameter: X-API-Key
  sources:
  - openapi/powerexpertindia-com-openapi.json
  type: apiKey
- bearerFormat: PEI API key
  description: 'Alternative header form: Authorization: Bearer <dedicated-api-key>.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/powerexpertindia-com-openapi.json
  type: http
slug: powerexpertindia-com-authentication
source_filename: powerexpertindia-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/powerexpertindia-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: XApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Dedicated PEI client key. Never place it in a URL or query string.\n  sources:\n  - openapi/powerexpertindia-com-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: PEI API key\n  description: 'Alternative header form: Authorization: Bearer <dedicated-api-key>.'\n  sources:\n  - openapi/powerexpertindia-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/powerexpertindia-com/authentication/powerexpertindia-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Energy
- Homes
- Inverters
- Battery
- Advisory
---
