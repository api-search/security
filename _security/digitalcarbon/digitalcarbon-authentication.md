---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: digitalcarbon-ping-api-openapi.yml
  format: yaml
  label: DigitalCarbon Ping API
  slug: digitalcarbon-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digitalcarbon/openapi/digitalcarbon-ping-api-openapi.yml
- filename: digitalcarbon-v0-beta-api-openapi.yml
  format: yaml
  label: DigitalCarbon V0 Beta API
  slug: digitalcarbon-v0-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digitalcarbon/openapi/digitalcarbon-v0-beta-api-openapi.yml
- filename: digitalcarbon-v1-beta-api-openapi.yml
  format: yaml
  label: DigitalCarbon V1 Beta API
  slug: digitalcarbon-v1-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digitalcarbon/openapi/digitalcarbon-v1-beta-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DigitalCarbon Authentication
name_suffix: Authentication
oauth_flows: []
overview: DigitalCarbon secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: DigitalCarbon
provider_slug: digitalcarbon
scheme_count: 1
schemes:
- description: 'Request header "X-API-Key : Your API key." Missing or invalid keys return 401 {"detail": "API Key is missing or invalid"}.'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/digitalcarbon-openapi.yml
  - https://www.digitalcarbon.ai/docs/v1_beta
  type: apiKey
slug: digitalcarbon-authentication
source_filename: digitalcarbon-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://www.digitalcarbon.ai/docs/v1_beta\ndocs: https://www.digitalcarbon.ai/docs/v1_beta\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Request header \"X-API-Key : Your API key.\" Missing or invalid keys return 401 {\"detail\": \"API Key is missing or invalid\"}.'\n  sources:\n  - openapi/digitalcarbon-openapi.yml\n  - https://www.digitalcarbon.ai/docs/v1_beta\nkey_provisioning: Not self-serve in the docs; the site offers \"Get Early Access\" for \"The Developer API\" and the docs direct questions to founders@digitalcarbon.ai.\nnote: The provider-hosted openapi.json (FastAPI) declares no securitySchemes; the X-API-Key scheme comes from the docs. No OAuth is documented, so no scopes artifact is written.\n"
source_yaml_url: https://artifacts.apis.io/digitalcarbon/authentication/digitalcarbon-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Gaussian Splatting
- 3D
- Artificial Intelligence
- Video Generation
- Computer Vision
- Digital Twins
---
