---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dataglade-equities-api-openapi.yml
  format: yaml
  label: Dataglade Equities API
  slug: dataglade-equities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataglade/openapi/dataglade-equities-api-openapi.yml
- filename: dataglade-holdings-api-openapi.yml
  format: yaml
  label: Dataglade Holdings API
  slug: dataglade-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataglade/openapi/dataglade-holdings-api-openapi.yml
- filename: dataglade-status-api-openapi.yml
  format: yaml
  label: Dataglade Status API
  slug: dataglade-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataglade/openapi/dataglade-status-api-openapi.yml
- filename: dataglade-yields-api-openapi.yml
  format: yaml
  label: Dataglade Yields API
  slug: dataglade-yields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataglade/openapi/dataglade-yields-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dataglade Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dataglade secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Dataglade
provider_slug: dataglade
scheme_count: 1
schemes:
- description: Pass your API key as a Bearer token in the `Authorization` header. Authentication is required for all API requests.
  format: 'Authorization: Bearer <token>'
  header: Authorization
  in: header
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/dataglade-openapi.yml
  - https://docs.dataglade.com/auth.md
  type: http
slug: dataglade-authentication
source_filename: dataglade-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.dataglade.com/auth.md\ndocs: https://docs.dataglade.com/auth\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <token>'\n  description: Pass your API key as a Bearer token in the `Authorization` header. Authentication is required for all API requests.\n  sources:\n  - openapi/dataglade-openapi.yml\n  - https://docs.dataglade.com/auth.md\ncredential_issuance:\n  self_serve: false\n  text: You can obtain an API key by [contacting us](mailto:sales@dataglade.com).\n  contact: sales@dataglade.com\nnotes:\n- The /yields/* operations in the OpenAPI also declare an optional `x-api-key` header parameter; the docs do not describe it, and the auth page documents only the Bearer header.\n"
source_yaml_url: https://artifacts.apis.io/dataglade/authentication/dataglade-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Financial Data
- Market Data
- Equities
- Fundamentals
- Earnings
- Artificial Intelligence
- Investment Research
---
