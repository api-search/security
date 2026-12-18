---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: detectionsai-authentication-api-openapi.yml
  format: yaml
  label: Detections.ai Authentication API
  slug: detectionsai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-authentication-api-openapi.yml
- filename: detectionsai-community-webhooks-api-openapi.yml
  format: yaml
  label: Detections.ai Community webhooks API
  slug: detectionsai-community-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-community-webhooks-api-openapi.yml
- filename: detectionsai-nightwatch-webhooks-api-openapi.yml
  format: yaml
  label: Detections.ai Nightwatch webhooks API
  slug: detectionsai-nightwatch-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-nightwatch-webhooks-api-openapi.yml
- filename: detectionsai-projects-api-openapi.yml
  format: yaml
  label: Detections.ai Projects API
  slug: detectionsai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-projects-api-openapi.yml
- filename: detectionsai-saved-filter-webhooks-api-openapi.yml
  format: yaml
  label: Detections.ai Saved filter webhooks API
  slug: detectionsai-saved-filter-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-saved-filter-webhooks-api-openapi.yml
- filename: detectionsai-tasks-api-openapi.yml
  format: yaml
  label: Detections.ai Tasks API
  slug: detectionsai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-tasks-api-openapi.yml
- filename: detectionsai-nightwatch-api-openapi.yml
  format: yaml
  label: Detections.ai Nightwatch API
  slug: detectionsai-nightwatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-nightwatch-api-openapi.yml
- filename: detectionsai-webhooks-api-openapi.yml
  format: yaml
  label: Detections.ai Webhooks API
  slug: detectionsai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Detections.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Detections.ai secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Detections.ai
provider_slug: detectionsai
scheme_count: 1
schemes:
- description: A detections.ai API key. Treat it as a secret.
  in: header
  name: ApiKey
  parameter: X-API-Key
  sources:
  - openapi/detectionsai-openapi.yml
  type: apiKey
slug: detectionsai-authentication
source_filename: detectionsai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://detections.ai/api/v1-beta/openapi.json\ndocs: https://detections.ai/api/v1-beta/docs/\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: A detections.ai API key. Treat it as a secret.\n  sources:\n  - openapi/detectionsai-openapi.yml\nnotes:\n- '\"The API key determines your team; do not send a team identifier in requests.\" (customer guide)'\n- GET /api/v1-beta/whoami (operationId whoami) returns the identity behind the key and draws on the read budget.\n- Webhook signing secrets (whsec_ prefix, standard base64 of 24 to 64 bytes) verify incoming deliveries and are distinct from the API key; a secret is shown once at creation and rotation \"is not currently available\".\n- The REST API and MCP server are listed under the Enterprise plan (pricing page).\n- The Logic Apps / Power Automate connector definition downloads\
  \ without an API key (\"No API key is needed\").\n"
source_yaml_url: https://artifacts.apis.io/detectionsai/authentication/detectionsai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Cybersecurity
- Detection Engineering
- Threat Hunting
- Threat Intelligence
- SIEM
- Security Operations
- MCP
---
