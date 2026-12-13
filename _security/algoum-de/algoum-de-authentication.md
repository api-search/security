---
anonymous_access: false
api_key_in: []
api_specs:
- filename: algoum-de-common-api-openapi.yml
  format: yaml
  label: Algoum Common API
  slug: algoum-de-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-common-api-openapi.yml
- filename: algoum-de-events-api-openapi.yml
  format: yaml
  label: Algoum Events API
  slug: algoum-de-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-events-api-openapi.yml
- filename: algoum-de-insider-api-openapi.yml
  format: yaml
  label: Algoum Insider API
  slug: algoum-de-insider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-insider-api-openapi.yml
- filename: algoum-de-institutional-api-openapi.yml
  format: yaml
  label: Algoum Institutional API
  slug: algoum-de-institutional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-institutional-api-openapi.yml
- filename: algoum-de-ownership-api-openapi.yml
  format: yaml
  label: Algoum Ownership API
  slug: algoum-de-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-ownership-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Algoum Authentication
name_suffix: Authentication
oauth_flows: []
overview: Algoum declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Algoum
provider_slug: algoum-de
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Send your API key as a Bearer token in the Authorization header.
  scheme: bearer
  type: http
slug: algoum-de-authentication
source_filename: algoum-de-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-10-30'\nmethod: searched\nsource: https://algoum.de/docs/conventions\nschemes:\n  - type: http\n    scheme: bearer\n    bearerFormat: JWT\n    description: \"Send your API key as a Bearer token in the Authorization header.\"\n"
source_yaml_url: https://artifacts.apis.io/algoum-de/authentication/algoum-de-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Finance
- SEC
- Insider Trading
- Institutional Holdings
- Material Events
- Beneficial Ownership
---
