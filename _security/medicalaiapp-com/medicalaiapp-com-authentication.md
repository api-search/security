---
anonymous_access: false
api_key_in: []
api_specs:
- filename: medicalaiapp-com-openapi.yml
  format: yaml
  label: Medical AI API
  slug: medicalaiapp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medicalaiapp-com/openapi/medicalaiapp-com-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Medical AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Medical AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Medical AI
provider_slug: medicalaiapp-com
scheme_count: 1
schemes:
- applies_to: 'all operations (document-level security): listModels, getBalance, createChatCompletion'
  credit: Only createChatCompletion requires prepaid credit; listModels and getBalance do not generate a completion.
  description: API keys are created in the developer dashboard after accepting the developer terms, holding an active paid Medical AI subscription and buying prepaid credit. The full key is shown once.
  format: 'Authorization: Bearer YOUR_KEY'
  header: Authorization
  key_check: GET /v1/models or GET /v1/balance checks a key without generating an answer.
  key_management:
    max_active_keys: 5
    rotation: To rotate, create a replacement, switch your server and revoke the old key.
    storage: Store it in a server-side secret named MEDICAL_AI_KEY; keep keys out of browser code, mobile apps, logs and repositories.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/medicalaiapp-com-openapi.yml
  type: http
slug: medicalaiapp-com-authentication
source_filename: medicalaiapp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Medical AI authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://medicalaiapp.com/docs\n- https://medicalaiapp.com/openapi.json\ndocs: https://medicalaiapp.com/docs\nschemes:\n- type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_KEY'\n  description: API keys are created in the developer dashboard after accepting the developer terms, holding an active paid\n    Medical AI subscription and buying prepaid credit. The full key is shown once.\n  key_management:\n    max_active_keys: 5\n    rotation: To rotate, create a replacement, switch your server and revoke the old key.\n    storage: Store it in a server-side secret named MEDICAL_AI_KEY; keep keys out of browser code, mobile apps, logs and repositories.\n  key_check: GET /v1/models or GET /v1/balance checks a key without generating an answer.\n  name: bearerAuth\n  applies_to: 'all operations (document-level security): listModels, getBalance, createChatCompletion'\n\
  \  credit: Only createChatCompletion requires prepaid credit; listModels and getBalance do not generate a completion.\n  sources:\n  - openapi/medicalaiapp-com-openapi.yml\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/medicalaiapp-com/authentication/medicalaiapp-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Healthcare
- Medical
- Clinical Decision Support
- LLM
- Search
- Citations
---
