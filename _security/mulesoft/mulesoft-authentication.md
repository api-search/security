---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mulesoft-applications-api-openapi.yml
  format: yaml
  label: MuleSoft Applications API
  slug: mulesoft-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mulesoft/openapi/mulesoft-applications-api-openapi.yml
- filename: mulesoft-environments-api-openapi.yml
  format: yaml
  label: MuleSoft Environments API
  slug: mulesoft-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mulesoft/openapi/mulesoft-environments-api-openapi.yml
- filename: mulesoft-organizations-api-openapi.yml
  format: yaml
  label: MuleSoft Organizations API
  slug: mulesoft-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mulesoft/openapi/mulesoft-organizations-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: MuleSoft Authentication
name_suffix: Authentication
oauth_flows: []
overview: MuleSoft secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: MuleSoft
provider_slug: mulesoft
scheme_count: 1
schemes:
- description: Anypoint Platform access token obtained via the Access Management API login endpoint or a connected app OAuth 2.0 flow.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/mulesoft-applications-api-openapi.yml
  - openapi/mulesoft-environments-api-openapi.yml
  - openapi/mulesoft-organizations-api-openapi.yml
  type: http
slug: mulesoft-authentication
source_filename: mulesoft-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/mulesoft-applications-api-openapi.yml, openapi/mulesoft-environments-api-openapi.yml,\n  openapi/mulesoft-organizations-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Anypoint Platform access token obtained via the Access Management API login endpoint\n    or a connected app OAuth 2.0 flow.\n  sources:\n  - openapi/mulesoft-applications-api-openapi.yml\n  - openapi/mulesoft-environments-api-openapi.yml\n  - openapi/mulesoft-organizations-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/mulesoft/authentication/mulesoft-authentication.yml
summary_line: http · 1 scheme
tags:
- API Gateway
- API Management
- Enterprise
- Integration
---
