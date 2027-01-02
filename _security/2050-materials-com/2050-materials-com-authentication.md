---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: 2050-materials-com-authentication-api-openapi.yml
  format: yaml
  label: 2050 Materials Authentication API
  slug: 2050-materials-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-authentication-api-openapi.yml
- filename: 2050-materials-com-best-match-api-openapi.yml
  format: yaml
  label: 2050 Materials Best Match API
  slug: 2050-materials-com-best-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-best-match-api-openapi.yml
- filename: 2050-materials-com-early-stage-carbon-estimation-api-openapi.yml
  format: yaml
  label: 2050 Materials Early-stage carbon estimation API
  slug: 2050-materials-com-early-stage-carbon-estimation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-early-stage-carbon-estimation-api-openapi.yml
- filename: 2050-materials-com-materials-api-openapi.yml
  format: yaml
  label: 2050 Materials Materials API
  slug: 2050-materials-com-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-materials-api-openapi.yml
- filename: 2050-materials-com-products-api-openapi.yml
  format: yaml
  label: 2050 Materials Products API
  slug: 2050-materials-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-products-api-openapi.yml
auth_types:
- apiKey
- bearer
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: 2050 Materials Authentication
name_suffix: Authentication
oauth_flows: []
overview: 2050 Materials secures its APIs with apiKey and bearer across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: 2050 Materials
provider_slug: 2050-materials-com
scheme_count: 3
schemes:
- description: Developer token generated on the platform account page (app.2050-materials.com/accounts/edit-account/). Used only to call GET /developer/api/token/getapitoken/.
  format: Bearer <developer_token>
  in: header
  name: DeveloperToken
  parameter: Authorization
  sources:
  - openapi/2050-materials-com-openapi.yml
  - https://docs.2050-materials.com/using-the-2050-materials-api.md
  type: apiKey
- description: Short-lived API token returned by token/getapitoken/ and token/refresh/, sent on every data call.
  format: Bearer <api_token>
  in: header
  lifetime: API tokens expire after 24 hours.
  name: JWT
  parameter: Authorization
  sources:
  - openapi/2050-materials-com-openapi.yml
  type: apiKey
- description: 'Sent with body {"refresh": "<refresh_token>"} to POST /developer/api/token/refresh/. Each refresh token works once and expires 24 hours after it was issued, or when the user logs out or changes password.'
  format: Bearer <refresh_token>
  in: header
  name: RefreshToken
  parameter: Authorization
  sources:
  - openapi/2050-materials-com-openapi.yml
  - https://docs.2050-materials.com/resources/version-log.md
  type: apiKey
slug: 2050-materials-com-authentication
source_filename: 2050-materials-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: 2050 Materials authentication\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://docs.2050-materials.com/using-the-2050-materials-api.md#authenticate-your-requests\ndocs: https://docs.2050-materials.com/using-the-2050-materials-api.md#authenticate-your-requests\nsummary:\n  types:\n  - apiKey\n  - bearer\n  api_key_in:\n  - header\nschemes:\n- name: DeveloperToken\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: Bearer <developer_token>\n  description: Developer token generated on the platform account page (app.2050-materials.com/accounts/edit-account/). Used only to call GET /developer/api/token/getapitoken/.\n  sources:\n  - openapi/2050-materials-com-openapi.yml\n  - https://docs.2050-materials.com/using-the-2050-materials-api.md\n- name: JWT\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: Bearer <api_token>\n  lifetime: API tokens expire after 24 hours.\n  description: Short-lived API token returned by token/getapitoken/\
  \ and token/refresh/, sent on every data call.\n  sources:\n  - openapi/2050-materials-com-openapi.yml\n- name: RefreshToken\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: Bearer <refresh_token>\n  description: 'Sent with body {\"refresh\": \"<refresh_token>\"} to POST /developer/api/token/refresh/. Each refresh token works once and expires 24 hours after it was issued, or when the user logs out or changes password.'\n  sources:\n  - openapi/2050-materials-com-openapi.yml\n  - https://docs.2050-materials.com/resources/version-log.md\n"
source_yaml_url: https://artifacts.apis.io/2050-materials-com/authentication/2050-materials-com-authentication.yml
summary_line: apiKey/bearer · 3 schemes
tags:
- Company
- Construction
- Embodied Carbon
- Sustainability
- Life Cycle Assessment
- EPD
- Building Materials
- Climate
---
