---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: vera-health-ai-chat-api-openapi.yml
  format: yaml
  label: Vera Health Chat API
  slug: vera-health-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vera-health-ai/openapi/vera-health-ai-chat-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vera Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vera Health secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vera Health
provider_slug: vera-health-ai
scheme_count: 1
schemes:
- description: API key for authentication. Contact support@verahealth.ai to obtain your API key.
  in: header
  name: apiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/vera-health-ai-openapi.yml
  - https://docs.verahealth.ai/docs/quickstart
  type: apiKey
slug: vera-health-ai-authentication
source_filename: vera-health-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.verahealth.ai/docs/quickstart\n- https://docs.verahealth.ai/docs/index\n- openapi/vera-health-ai-openapi.yml\ndocs: https://docs.verahealth.ai/docs/quickstart\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API key for authentication. Contact support@verahealth.ai to obtain your API key.\n  sources:\n  - openapi/vera-health-ai-openapi.yml\n  - https://docs.verahealth.ai/docs/quickstart\nkey_issuance: Contact support@verahealth.ai to request credentials (no self-serve signup documented).\nnotes:\n- Both versions take your API key in the `x-api-key` header. Your key is enabled for one or both. (docs/index)\n- POST /api/chat/v3 is enabled per API key; a key not enabled for it receives 403. Call it server to server -- no\n  CORS headers are sent.\n- A 401 means the key is missing or invalid; retrying will\
  \ not help.\n"
source_yaml_url: https://artifacts.apis.io/vera-health-ai/authentication/vera-health-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Healthcare
- Medical Research
- Clinical Decision Support
- Artificial Intelligence
- Server-Sent Events
- Generative AI
---
