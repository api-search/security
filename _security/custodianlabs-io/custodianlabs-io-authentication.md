---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: custodianlabs-io-assistants-api-openapi.yml
  format: yaml
  label: Custodian Labs Assistants API
  slug: custodianlabs-io-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-assistants-api-openapi.yml
- filename: custodianlabs-io-chat-api-openapi.yml
  format: yaml
  label: Custodian Labs Chat API
  slug: custodianlabs-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-chat-api-openapi.yml
- filename: custodianlabs-io-collections-api-openapi.yml
  format: yaml
  label: Custodian Labs Collections API
  slug: custodianlabs-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-collections-api-openapi.yml
- filename: custodianlabs-io-credentials-api-openapi.yml
  format: yaml
  label: Custodian Labs Credentials API
  slug: custodianlabs-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-credentials-api-openapi.yml
- filename: custodianlabs-io-custodian-ai-de-identification-api-api-openapi.yml
  format: yaml
  label: Custodian Labs Custodian AI De Identification API
  slug: custodianlabs-io-custodian-ai-de-identification-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-custodian-ai-de-identification-api-api-openapi.yml
- filename: custodianlabs-io-custodian-squads-api-openapi.yml
  format: yaml
  label: Custodian Labs Custodian Squads API
  slug: custodianlabs-io-custodian-squads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-custodian-squads-api-openapi.yml
- filename: custodianlabs-io-de-identification-api-openapi.yml
  format: yaml
  label: Custodian Labs De Identification API
  slug: custodianlabs-io-de-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-de-identification-api-openapi.yml
- filename: custodianlabs-io-deployments-api-openapi.yml
  format: yaml
  label: Custodian Labs Deployments API
  slug: custodianlabs-io-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-deployments-api-openapi.yml
- filename: custodianlabs-io-flow-builder-api-openapi.yml
  format: yaml
  label: Custodian Labs Flow Builder API
  slug: custodianlabs-io-flow-builder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-flow-builder-api-openapi.yml
- filename: custodianlabs-io-guards-api-openapi.yml
  format: yaml
  label: Custodian Labs Guards API
  slug: custodianlabs-io-guards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-guards-api-openapi.yml
- filename: custodianlabs-io-masking-api-openapi.yml
  format: yaml
  label: Custodian Labs Masking API
  slug: custodianlabs-io-masking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-masking-api-openapi.yml
- filename: custodianlabs-io-privacy-api-openapi.yml
  format: yaml
  label: Custodian Labs Privacy API
  slug: custodianlabs-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-privacy-api-openapi.yml
- filename: custodianlabs-io-rag-api-openapi.yml
  format: yaml
  label: Custodian Labs Rag API
  slug: custodianlabs-io-rag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-rag-api-openapi.yml
- filename: custodianlabs-io-security-admin-api-openapi.yml
  format: yaml
  label: Custodian Labs Security Admin API
  slug: custodianlabs-io-security-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-security-admin-api-openapi.yml
- filename: custodianlabs-io-system-api-openapi.yml
  format: yaml
  label: Custodian Labs System API
  slug: custodianlabs-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-system-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Custodian Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Custodian Labs secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Custodian Labs
provider_slug: custodianlabs-io
scheme_count: 2
schemes:
- applies_to:
  - Platform API (platform.custodianlabs.io/v1)
  - Guardian Layer API (privacy.custodianlabs.io/api/v1)
  in: header
  name: APIKeyHeader
  note: The Guardian Layer contract declares it; the Platform contract declares no securityScheme, but the docs require X-API-Key on every request.
  parameter: X-API-Key
  sources:
  - openapi/custodianlabs-io-guardian-layer-openapi.yml
  - https://docs.custodianlabs.io/api/platform/authentication
  type: apiKey
- applies_to:
  - MCP server (mcp.custodianlabs.io/mcp)
  name: MCPBearer
  note: 'Same API key sent as Authorization: Bearer; no header returns 401 Missing API key.'
  scheme: bearer
  sources:
  - https://docs.custodianlabs.io/mcp/authentication
  type: http
slug: custodianlabs-io-authentication
source_filename: custodianlabs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.custodianlabs.io/api/platform/authentication\ndocs: https://docs.custodianlabs.io/api/platform/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  applies_to:\n  - Platform API (platform.custodianlabs.io/v1)\n  - Guardian Layer API (privacy.custodianlabs.io/api/v1)\n  sources:\n  - openapi/custodianlabs-io-guardian-layer-openapi.yml\n  - https://docs.custodianlabs.io/api/platform/authentication\n  note: The Guardian Layer contract declares it; the Platform contract declares no securityScheme, but the docs require X-API-Key on every request.\n- name: MCPBearer\n  type: http\n  scheme: bearer\n  applies_to:\n  - MCP server (mcp.custodianlabs.io/mcp)\n  sources:\n  - https://docs.custodianlabs.io/mcp/authentication\n  note: 'Same API key sent as Authorization: Bearer; no header returns 401 Missing\
  \ API key.'\nkey_format:\n  prefix: custodian_labs_\n  source: https://docs.custodianlabs.io/api/platform/authentication\nkey_lifecycle: Keys are created when a plan is activated in the Dashboard (Free or Pro) and are tied to the plan; when the plan lapses the key expires and requests return 403 (REST) or 401 Invalid API key (MCP).\nenv_vars:\n- CUSTODIAN_SDK_API_KEY\n- CUSTODIAN_SDK_BASE_URL\n- CUSTODIAN_MASKING_BASE_URL\nstatus_codes:\n  '401': Key missing, invalid, or inactive\n  '403': Key expired\n  '429': Token or request limit hit\ndocs_pages:\n- https://docs.custodianlabs.io/api/platform/authentication\n- https://docs.custodianlabs.io/api/guardian-layer/authentication\n- https://docs.custodianlabs.io/mcp/authentication\n- https://docs.custodianlabs.io/account/use-api-keys-securely\n- https://docs.custodianlabs.io/account/billing/api-key-expiration\n"
source_yaml_url: https://artifacts.apis.io/custodianlabs-io/authentication/custodianlabs-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- AI Agents
- Artificial Intelligence
- Multi-Agent
- Privacy
- PII
- De-Identification
- RAG
- MCP
- LLM
---
