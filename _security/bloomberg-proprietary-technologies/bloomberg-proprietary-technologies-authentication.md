---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: bloomberg-proprietary-technologies-openfigi-openapi.yml
  format: yaml
  label: Bloomberg FIGI API
  slug: figi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-proprietary-technologies/openapi/bloomberg-proprietary-technologies-openfigi-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Bloomberg Proprietary Technologies Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bloomberg Proprietary Technologies secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Bloomberg Proprietary Technologies
provider_slug: bloomberg-proprietary-technologies
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-OPENFIGI-APIKEY
  sources:
  - openapi/bloomberg-proprietary-technologies-openfigi-openapi.yml
  type: apiKey
slug: bloomberg-proprietary-technologies-authentication
source_filename: bloomberg-proprietary-technologies-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/bloomberg-proprietary-technologies-openfigi-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-OPENFIGI-APIKEY\n  sources:\n  - openapi/bloomberg-proprietary-technologies-openfigi-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/bloomberg-proprietary-technologies/authentication/bloomberg-proprietary-technologies-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Proprietary Technology
- BLPAPI
- BQL
- FIGI
- B-PIPE
- Financial Technology
- Bloomberg
---
