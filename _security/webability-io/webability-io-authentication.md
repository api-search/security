---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: webability-io-forms-api-openapi.yml
  format: yaml
  label: WebAbility Forms API
  slug: webability-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webability-io/openapi/webability-io-forms-api-openapi.yml
- filename: webability-io-scans-api-openapi.yml
  format: yaml
  label: WebAbility Scans API
  slug: webability-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webability-io/openapi/webability-io-scans-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: WebAbility Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: WebAbility secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: WebAbility
provider_slug: webability-io
scheme_count: 2
schemes:
- flows:
  - flow: clientCredentials
    scopes: 4
    tokenUrl: https://api.webability.io/oauth/token
  name: webabilityToken
  sources:
  - openapi/webability-io-openapi.json
  type: oauth2
- description: Legacy header auth. Prefer OAuth clientCredentials scopes.
  in: header
  name: webabilityHeader
  parameter: x-webability-token
  sources:
  - openapi/webability-io-openapi.json
  type: apiKey
slug: webability-io-authentication
source_filename: webability-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/webability-io-openapi.json\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: webabilityToken\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.webability.io/oauth/token\n    scopes: 4\n  sources:\n  - openapi/webability-io-openapi.json\n- name: webabilityHeader\n  type: apiKey\n  in: header\n  parameter: x-webability-token\n  description: Legacy header auth. Prefer OAuth clientCredentials scopes.\n  sources:\n  - openapi/webability-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/webability-io/authentication/webability-io-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Accessibility
- Artificial Intelligence
- Compliance
- Software-as-a-Service
---
