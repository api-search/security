---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: unsiloed-ai-authentication-api-openapi.yml
  format: yaml
  label: Unsiloed AI Authentication API
  slug: unsiloed-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-authentication-api-openapi.yml
- filename: unsiloed-ai-batch-api-openapi.yml
  format: yaml
  label: Unsiloed AI Batch API
  slug: unsiloed-ai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-batch-api-openapi.yml
- filename: unsiloed-ai-classify-api-openapi.yml
  format: yaml
  label: Unsiloed AI Classify API
  slug: unsiloed-ai-classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-classify-api-openapi.yml
- filename: unsiloed-ai-extract-api-openapi.yml
  format: yaml
  label: Unsiloed AI Extract API
  slug: unsiloed-ai-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-extract-api-openapi.yml
- filename: unsiloed-ai-health-api-openapi.yml
  format: yaml
  label: Unsiloed AI Health API
  slug: unsiloed-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-health-api-openapi.yml
- filename: unsiloed-ai-jobs-api-openapi.yml
  format: yaml
  label: Unsiloed AI Jobs API
  slug: unsiloed-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-jobs-api-openapi.yml
- filename: unsiloed-ai-org-api-openapi.yml
  format: yaml
  label: Unsiloed AI Org API
  slug: unsiloed-ai-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-org-api-openapi.yml
- filename: unsiloed-ai-parse-api-openapi.yml
  format: yaml
  label: Unsiloed AI Parse API
  slug: unsiloed-ai-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-parse-api-openapi.yml
- filename: unsiloed-ai-parse-v2-presigned-upload-api-openapi.yml
  format: yaml
  label: Unsiloed AI Parse v2 (Presigned Upload) API
  slug: unsiloed-ai-parse-v2-presigned-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-parse-v2-presigned-upload-api-openapi.yml
- filename: unsiloed-ai-parse-vision-api-compatible-api-openapi.yml
  format: yaml
  label: Unsiloed AI Parse (Vision-API Compatible) API
  slug: unsiloed-ai-parse-vision-api-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-parse-vision-api-compatible-api-openapi.yml
- filename: unsiloed-ai-pdf-editor-api-openapi.yml
  format: yaml
  label: Unsiloed AI Pdf Editor API
  slug: unsiloed-ai-pdf-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-pdf-editor-api-openapi.yml
- filename: unsiloed-ai-splitter-api-openapi.yml
  format: yaml
  label: Unsiloed AI Splitter API
  slug: unsiloed-ai-splitter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-splitter-api-openapi.yml
- filename: unsiloed-ai-suggest-schema-api-openapi.yml
  format: yaml
  label: Unsiloed AI Suggest Schema API
  slug: unsiloed-ai-suggest-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-suggest-schema-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Unsiloed AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unsiloed AI secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Unsiloed AI
provider_slug: unsiloed-ai
scheme_count: 3
schemes:
- in: header
  name: apiKeyAuth
  parameter: api-key
  sources:
  - openapi/unsiloed-ai-openapi.yml
  - openapi/unsiloed-ai-parser-v1-openapi.yml
  type: apiKey
- description: API key for authentication. Use 'Bearer <your_api_key>'
  name: api_key
  scheme: bearer
  sources:
  - openapi/unsiloed-ai-parser-v2-openapi.yml
  type: http
- applies_to: https://mcp.unsiloed.ai/mcp (MCP server only)
  authorization_server: https://hydra.unsiloed.ai
  dynamic_client_registration: true
  evidence:
  - https://mcp.unsiloed.ai/.well-known/oauth-protected-resource (200)
  - https://mcp.unsiloed.ai/.well-known/oauth-authorization-server (200)
  flows:
  - authorization_code
  name: mcp-oauth
  note: The MCP docs say "No API keys" for the connector; sign-in is OAuth with four consented permissions. The REST API uses the api-key header (UNSILOED_API_KEY env var per the provider skill); the v2 parser spec declares Bearer <api_key>.
  scopes:
  - parse
  - classify
  - extract
  - offline_access
  type: oauth2
slug: unsiloed-ai-authentication
source_filename: unsiloed-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.unsiloed.ai/docs/.well-known/agent-skills/unsiloed/skill.md; https://www.unsiloed.ai/docs/integrations/mcp-server.md; openapi/unsiloed-ai-openapi.yml, openapi/unsiloed-ai-parser-v1-openapi.yml, openapi/unsiloed-ai-parser-v2-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: api-key\n  sources:\n  - openapi/unsiloed-ai-openapi.yml\n  - openapi/unsiloed-ai-parser-v1-openapi.yml\n- name: api_key\n  type: http\n  scheme: bearer\n  description: API key for authentication. Use 'Bearer <your_api_key>'\n  sources:\n  - openapi/unsiloed-ai-parser-v2-openapi.yml\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://mcp.unsiloed.ai/mcp (MCP server only)\n  authorization_server: https://hydra.unsiloed.ai\n  flows:\n  - authorization_code\n  dynamic_client_registration: true\n  scopes:\n  - parse\n  - classify\n\
  \  - extract\n  - offline_access\n  evidence:\n  - https://mcp.unsiloed.ai/.well-known/oauth-protected-resource (200)\n  - https://mcp.unsiloed.ai/.well-known/oauth-authorization-server (200)\n  note: The MCP docs say \"No API keys\" for the connector; sign-in is OAuth with four consented permissions. The REST API uses the api-key header (UNSILOED_API_KEY env var per the provider skill); the v2 parser spec declares Bearer <api_key>.\ndocs: https://www.unsiloed.ai/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/unsiloed-ai/authentication/unsiloed-ai-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Document Processing
- Document AI
- OCR
- PDF Parsing
- Data Extraction
- Artificial Intelligence
- RAG
- MCP
---
