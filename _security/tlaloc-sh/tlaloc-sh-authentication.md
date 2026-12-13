---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tlaloc-sh-cep-api-openapi.yml
  format: yaml
  label: Tlaloc CEP API
  slug: tlaloc-sh-cep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-cep-api-openapi.yml
- filename: tlaloc-sh-cfdi-api-openapi.yml
  format: yaml
  label: Tlaloc CFDI API
  slug: tlaloc-sh-cfdi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-cfdi-api-openapi.yml
- filename: tlaloc-sh-curp-api-openapi.yml
  format: yaml
  label: Tlaloc CURP API
  slug: tlaloc-sh-curp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-curp-api-openapi.yml
- filename: tlaloc-sh-dof-api-openapi.yml
  format: yaml
  label: Tlaloc DOF API
  slug: tlaloc-sh-dof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-dof-api-openapi.yml
- filename: tlaloc-sh-geo-api-openapi.yml
  format: yaml
  label: Tlaloc Geo API
  slug: tlaloc-sh-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-geo-api-openapi.yml
- filename: tlaloc-sh-healthz-api-openapi.yml
  format: yaml
  label: Tlaloc Healthz API
  slug: tlaloc-sh-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-healthz-api-openapi.yml
- filename: tlaloc-sh-mexico-api-api-openapi.yml
  format: yaml
  label: Tlaloc Mexico API
  slug: tlaloc-sh-mexico-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-mexico-api-api-openapi.yml
- filename: tlaloc-sh-phone-numbers-api-openapi.yml
  format: yaml
  label: Tlaloc Phone Numbers API
  slug: tlaloc-sh-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-phone-numbers-api-openapi.yml
- filename: tlaloc-sh-readyz-api-openapi.yml
  format: yaml
  label: Tlaloc Readyz API
  slug: tlaloc-sh-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-readyz-api-openapi.yml
- filename: tlaloc-sh-rfc-api-openapi.yml
  format: yaml
  label: Tlaloc RFC API
  slug: tlaloc-sh-rfc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-rfc-api-openapi.yml
- filename: tlaloc-sh-zip-codes-api-openapi.yml
  format: yaml
  label: Tlaloc ZIP Codes API
  slug: tlaloc-sh-zip-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-zip-codes-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Tlaloc Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tlaloc secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Tlaloc
provider_slug: tlaloc-sh
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/tlaloc-sh-openapi.json
  type: http
slug: tlaloc-sh-authentication
source_filename: tlaloc-sh-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/tlaloc-sh-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/tlaloc-sh-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tlaloc-sh/authentication/tlaloc-sh-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Data Validation
- Mexico
- Payments
- Services
---
