---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: dxpert-ai-account-api-openapi.yml
  format: yaml
  label: dxpert.ai Account API
  slug: dxpert-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-account-api-openapi.yml
- filename: dxpert-ai-agents-api-openapi.yml
  format: yaml
  label: dxpert.ai Agents API
  slug: dxpert-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-agents-api-openapi.yml
- filename: dxpert-ai-architect-api-openapi.yml
  format: yaml
  label: dxpert.ai Architect API
  slug: dxpert-ai-architect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-architect-api-openapi.yml
- filename: dxpert-ai-billing-api-openapi.yml
  format: yaml
  label: dxpert.ai Billing API
  slug: dxpert-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-billing-api-openapi.yml
- filename: dxpert-ai-billing-portal-api-openapi.yml
  format: yaml
  label: dxpert.ai Billing Portal API
  slug: dxpert-ai-billing-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-billing-portal-api-openapi.yml
- filename: dxpert-ai-catalog-api-openapi.yml
  format: yaml
  label: dxpert.ai Catalog API
  slug: dxpert-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-catalog-api-openapi.yml
- filename: dxpert-ai-chat-api-openapi.yml
  format: yaml
  label: dxpert.ai Chat API
  slug: dxpert-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-chat-api-openapi.yml
- filename: dxpert-ai-checkout-api-openapi.yml
  format: yaml
  label: dxpert.ai Checkout API
  slug: dxpert-ai-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-checkout-api-openapi.yml
- filename: dxpert-ai-diagnostic-api-openapi.yml
  format: yaml
  label: dxpert.ai Diagnostic API
  slug: dxpert-ai-diagnostic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-diagnostic-api-openapi.yml
- filename: dxpert-ai-health-api-openapi.yml
  format: yaml
  label: dxpert.ai Health API
  slug: dxpert-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-health-api-openapi.yml
- filename: dxpert-ai-runtime-api-openapi.yml
  format: yaml
  label: dxpert.ai Runtime API
  slug: dxpert-ai-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-runtime-api-openapi.yml
- filename: dxpert-ai-system-capabilities-json-api-openapi.yml
  format: yaml
  label: dxpert.ai System Capabilities.json API
  slug: dxpert-ai-system-capabilities-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-system-capabilities-json-api-openapi.yml
- filename: dxpert-ai-tools-api-openapi.yml
  format: yaml
  label: dxpert.ai Tools API
  slug: dxpert-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dxpert-ai/openapi/dxpert-ai-tools-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: dxpert.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: dxpert.ai secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: dxpert.ai
provider_slug: dxpert-ai
scheme_count: 2
schemes:
- description: Account API key with the dxp_ prefix. "Auth is a `X-Api-Key` header once you have a key." The key is shown once on creation; keys are stored hashed.
  in: header
  name: ApiKey
  parameter: X-Api-Key
  sources:
  - openapi/dxpert-ai-openapi.yml
  - https://dxpert.ai/llms.txt
  type: apiKey
- description: Bearer session token returned by account signup/login; required for account-management operations (keys, profile, invoices, billing portal, service cancel).
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/dxpert-ai-openapi.yml
  - https://dxpert.ai/llms.txt
  type: http
slug: dxpert-ai-authentication
source_filename: dxpert-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dxpert.ai/llms.txt\ndocs: https://dxpert.ai/api.html\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  key_prefix: dxp_\n  unauthenticated_operations:\n  - diagnostic_api_diagnostic_post\n  - catalog_api_catalog_get\n  - agents_public_catalog_api_agents_catalog_get\n  - get_runtime_manifest_api_runtime_manifest_get\n  - billing_mode_api_billing_mode_get\n  - health_health_get\n  - system_capabilities_manifest_system_capabilities_json_get\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Account API key with the dxp_ prefix. \"Auth is a `X-Api-Key` header once you have a key.\" The key is shown once on creation; keys are stored hashed.\n  sources:\n  - openapi/dxpert-ai-openapi.yml\n  - https://dxpert.ai/llms.txt\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Bearer session token returned by account signup/login; required for account-management\
  \ operations (keys, profile, invoices, billing portal, service cancel).\n  sources:\n  - openapi/dxpert-ai-openapi.yml\n  - https://dxpert.ai/llms.txt\nkey_lifecycle:\n  obtain: Sign up (returns a Bearer session token), then call POST /api/account/keys/ensure with that token; the first call returns the dxp_ key once (created true), later calls never rotate it and answer has_key true with the key prefix.\n  rotate: POST /api/account/keys (or Account -> API key in the web UI) rotates and revokes the old key.\n  revoke: DELETE /api/account/keys/{key_id}\n  source: https://dxpert.ai/llms.txt\nmcp_auth:\n  '@dxpert/mcp': Reads DXPERT_API_KEY (and optionally DXPERT_API_BASE) from the environment.\n  '@dxpert/uns-tools': No API key, no account, no environment variables.\nnotes: Not probed. Authentication, account and key endpoints were read from the published contract and llms.txt only.\n"
source_yaml_url: https://artifacts.apis.io/dxpert-ai/authentication/dxpert-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Industrial AI
- Industry 4.0
- Manufacturing
- Unified Namespace
- Digital Transformation
- AI Agents
- MCP
---
