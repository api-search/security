---
anonymous_access: false
api_key_in: []
api_specs:
- filename: peppr-ai-call-analysis-api-openapi.yml
  format: yaml
  label: Peppr Call Analysis API
  slug: peppr-ai-call-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-call-analysis-api-openapi.yml
- filename: peppr-ai-call-notes-api-openapi.yml
  format: yaml
  label: Peppr Call Notes API
  slug: peppr-ai-call-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-call-notes-api-openapi.yml
- filename: peppr-ai-dashboard-api-openapi.yml
  format: yaml
  label: Peppr Dashboard API
  slug: peppr-ai-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-dashboard-api-openapi.yml
- filename: peppr-ai-knowledge-base-api-openapi.yml
  format: yaml
  label: Peppr Knowledge Base API
  slug: peppr-ai-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-knowledge-base-api-openapi.yml
- filename: peppr-ai-qa-pairs-api-openapi.yml
  format: yaml
  label: Peppr QA Pairs API
  slug: peppr-ai-qa-pairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-qa-pairs-api-openapi.yml
- filename: peppr-ai-sessions-api-openapi.yml
  format: yaml
  label: Peppr Sessions API
  slug: peppr-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-sessions-api-openapi.yml
- filename: peppr-ai-system-api-openapi.yml
  format: yaml
  label: Peppr System API
  slug: peppr-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-system-api-openapi.yml
- filename: peppr-ai-transcripts-api-openapi.yml
  format: yaml
  label: Peppr Transcripts API
  slug: peppr-ai-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-transcripts-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Peppr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Peppr secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Peppr
provider_slug: peppr-ai
scheme_count: 1
schemes:
- bearerFormat: API Key
  description: 'Pass your API key in the `Authorization` header:

    ```

    Authorization: Bearer pk_live_...

    ```'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/peppr-ai-caspr-openapi.yml
  type: http
slug: peppr-ai-authentication
source_filename: peppr-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/peppr-ai-caspr-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: |-\n    Pass your API key in the `Authorization` header:\n    ```\n    Authorization: Bearer pk_live_...\n    ```\n  sources:\n  - openapi/peppr-ai-caspr-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/peppr-ai/authentication/peppr-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- AI Copilot
- Call Analytics
- Sales Enablement
- Conversation Intelligence
- Knowledge Management
- Sales Coaching
- Integration
---
