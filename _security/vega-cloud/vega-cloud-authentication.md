---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vega-cloud-clients-api-openapi.yml
  format: yaml
  label: Vega Cloud Clients API
  slug: vega-cloud-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vega-cloud/openapi/vega-cloud-clients-api-openapi.yml
- filename: vega-cloud-expiration-api-openapi.yml
  format: yaml
  label: Vega Cloud Expiration API
  slug: vega-cloud-expiration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vega-cloud/openapi/vega-cloud-expiration-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Vega Cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vega Cloud secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vega Cloud
provider_slug: vega-cloud
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: vegaAuth
  scheme: bearer
  sources:
  - openapi/vega-cloud-identity-client-registration-openapi.yml
  type: http
slug: vega-cloud-authentication
source_filename: vega-cloud-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/vega-cloud-identity-client-registration-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: vegaAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/vega-cloud-identity-client-registration-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/vega-cloud/authentication/vega-cloud-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- FinOps
- Cloud Cost Management
- Cloud Optimization
- Multi-Cloud
- Software-as-a-Service
---
