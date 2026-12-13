---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scadenzario-app-deadlines-api-openapi.yml
  format: yaml
  label: Scadenzario Deadlines API
  slug: scadenzario-app-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scadenzario-app/openapi/scadenzario-app-deadlines-api-openapi.yml
- filename: scadenzario-app-labels-api-openapi.yml
  format: yaml
  label: Scadenzario Labels API
  slug: scadenzario-app-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scadenzario-app/openapi/scadenzario-app-labels-api-openapi.yml
- filename: scadenzario-app-me-api-openapi.yml
  format: yaml
  label: Scadenzario Me API
  slug: scadenzario-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scadenzario-app/openapi/scadenzario-app-me-api-openapi.yml
- filename: scadenzario-app-summary-api-openapi.yml
  format: yaml
  label: Scadenzario Summary API
  slug: scadenzario-app-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scadenzario-app/openapi/scadenzario-app-summary-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Scadenzario Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scadenzario secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Scadenzario
provider_slug: scadenzario-app
scheme_count: 1
schemes:
- description: Personal API/MCP token generated in the app (Settings > Analyze with AI). Never in query strings.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/scadenzario-app-openapi.json
  type: http
slug: scadenzario-app-authentication
source_filename: scadenzario-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/scadenzario-app-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Personal API/MCP token generated in the app (Settings > Analyze with AI). Never\n    in query strings.\n  sources:\n  - openapi/scadenzario-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/scadenzario-app/authentication/scadenzario-app-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
---
