---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: 3d-look-persons-api-openapi.yml
  format: yaml
  label: 3DLOOK Persons API
  slug: 3d-look-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3d-look/openapi/3d-look-persons-api-openapi.yml
- filename: 3d-look-rest-auth-api-openapi.yml
  format: yaml
  label: 3DLOOK Rest Auth API
  slug: 3d-look-rest-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3d-look/openapi/3d-look-rest-auth-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: 3DLOOK Authentication
name_suffix: Authentication
oauth_flows: []
overview: 3DLOOK secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: 3DLOOK
provider_slug: 3d-look
scheme_count: 2
schemes:
- api: SAIA Perfect Fit / Mobile Tailor (MTM) API
  docs: https://saia.3dlook.me/docs/
  format: APIKey <YOUR_API_KEY>
  in: header
  key_source: Mobile Tailor admin panel
  name: SaiaApiKey
  parameter: Authorization
  sources:
  - https://saia.3dlook.me/docs/
  type: apiKey
- api: FitXpress API
  docs: https://docs.fitxpress.3dlook.me/
  format: Token <ACCESS_TOKEN>
  in: header
  name: FitXpressToken
  parameter: Authorization
  sources:
  - https://docs.fitxpress.3dlook.me/
  type: apiKey
slug: 3d-look-authentication
source_filename: 3d-look-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-17'\nmethod: searched\nsource: https://saia.3dlook.me/docs/ ; https://docs.fitxpress.3dlook.me/\nsummary:\n  types: [apiKey]\n  api_key_in: [header]\n  oauth2_flows: []\n  notes: API-key / token authentication carried in the Authorization header; no OAuth2 surface documented.\nschemes:\n- name: SaiaApiKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: \"APIKey <YOUR_API_KEY>\"\n  api: SAIA Perfect Fit / Mobile Tailor (MTM) API\n  docs: https://saia.3dlook.me/docs/\n  key_source: Mobile Tailor admin panel\n  sources: [https://saia.3dlook.me/docs/]\n- name: FitXpressToken\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: \"Token <ACCESS_TOKEN>\"\n  api: FitXpress API\n  docs: https://docs.fitxpress.3dlook.me/\n  sources: [https://docs.fitxpress.3dlook.me/]\n"
source_yaml_url: https://artifacts.apis.io/3d-look/authentication/3d-look-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Body Measurement
- Computer Vision
- Artificial Intelligence
- Apparel
- Fashion Technology
- Health and Fitness
- Sizing
- 3D Body Scanning
- SDK
---
