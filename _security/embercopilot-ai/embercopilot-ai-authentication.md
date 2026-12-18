---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: embercopilot-ai-eligibility-api-openapi.yml
  format: yaml
  label: Ember Eligibility API
  slug: eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-eligibility-api-openapi.yml
- filename: embercopilot-ai-charge-capture-api-openapi.yml
  format: yaml
  label: Ember AI Charge Capture API
  slug: embercopilot-ai-charge-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-charge-capture-api-openapi.yml
- filename: embercopilot-ai-coding-audit-api-openapi.yml
  format: yaml
  label: Ember AI Coding Audit API
  slug: embercopilot-ai-coding-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-coding-audit-api-openapi.yml
- filename: embercopilot-ai-e-m-coding-api-openapi.yml
  format: yaml
  label: Ember AI E/M Coding API
  slug: embercopilot-ai-e-m-coding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-e-m-coding-api-openapi.yml
- filename: embercopilot-ai-edi-api-openapi.yml
  format: yaml
  label: Ember AI Edi API
  slug: embercopilot-ai-edi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-edi-api-openapi.yml
- filename: embercopilot-ai-medicare-discovery-api-openapi.yml
  format: yaml
  label: Ember AI Medicare Discovery API
  slug: embercopilot-ai-medicare-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-medicare-discovery-api-openapi.yml
- filename: embercopilot-ai-payers-api-openapi.yml
  format: yaml
  label: Ember AI Payers API
  slug: embercopilot-ai-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-payers-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ember AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ember AI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Ember AI
provider_slug: embercopilot-ai
scheme_count: 1
schemes:
- description: 'API key for authentication. Include in the `Authorization` header using Bearer format:

    ```

    Authorization: Bearer sk_live_...

    ```'
  format: 'Authorization: Bearer sk_live_...'
  in: header
  name: ApiKeyAuth
  note: The EDI and Eligibility specs declare the header name in lowercase (authorization) with a shorter description; HTTP header names are case-insensitive, so this is one scheme. Organization ownership is determined by the API key.
  parameter: Authorization
  sources:
  - openapi/embercopilot-ai-edi-file-ingestion-api-openapi.yml
  - openapi/embercopilot-ai-eligibility-api-openapi.yml
  - openapi/embercopilot-ai-medical-coding-api-openapi.yml
  type: apiKey
slug: embercopilot-ai-authentication
source_filename: embercopilot-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.embercopilot.ai/reference/evaluateem.md\ndocs: https://docs.embercopilot.ai/reference/evaluateem.md\nprovisioning_docs: https://help.embercopilot.ai/en/articles/9874291-does-ember-provide-an-api\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  key_prefixes:\n  - sk_live_\n  provisioning: \"Yes, Ember offers API integration as part of our enterprise plan. ... please contact us to obtain your API key.\"\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: 'Authorization: Bearer sk_live_...'\n  description: |-\n    API key for authentication. Include in the `Authorization` header using Bearer format:\n    ```\n    Authorization: Bearer sk_live_...\n    ```\n  note: The EDI and Eligibility specs declare the header name in lowercase (authorization) with a shorter description; HTTP header names are case-insensitive, so this is one scheme. Organization ownership\
  \ is determined by the API key.\n  sources:\n  - openapi/embercopilot-ai-edi-file-ingestion-api-openapi.yml\n  - openapi/embercopilot-ai-eligibility-api-openapi.yml\n  - openapi/embercopilot-ai-medical-coding-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/embercopilot-ai/authentication/embercopilot-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Healthcare
- Revenue Cycle Management
- Medical Coding
- Artificial Intelligence
- Insurance Eligibility
- EDI
- Prior Authorization
---
