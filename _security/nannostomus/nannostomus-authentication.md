---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: nannostomus-openapi.yml
  format: yaml
  label: Nannostomus Sex Offender API
  slug: nannostomus
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nannostomus/openapi/nannostomus-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Nannostomus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nannostomus secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Nannostomus
provider_slug: nannostomus
scheme_count: 1
schemes:
- description: Pass your API key in the `x-api-key` request header.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/nannostomus-openapi.yml
  type: apiKey
slug: nannostomus-authentication
source_filename: nannostomus-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: derived\nsource: openapi/nannostomus-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Pass your API key in the `x-api-key` request header.\n  sources:\n  - openapi/nannostomus-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/nannostomus/authentication/nannostomus-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Public Safety
- Sex Offenders
- Government
- Search
- Records
- Public Records
- Geospatial
- Background Checks
---
