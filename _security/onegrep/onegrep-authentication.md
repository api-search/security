---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: onegrep-account-api-openapi.yml
  format: yaml
  label: OneGrep Account API
  slug: onegrep-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-account-api-openapi.yml
- filename: onegrep-ai-txt-api-openapi.yml
  format: yaml
  label: OneGrep Ai.txt API
  slug: onegrep-ai-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-ai-txt-api-openapi.yml
- filename: onegrep-audit-api-openapi.yml
  format: yaml
  label: OneGrep Audit API
  slug: onegrep-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-audit-api-openapi.yml
- filename: onegrep-flags-api-openapi.yml
  format: yaml
  label: OneGrep Flags API
  slug: onegrep-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-flags-api-openapi.yml
- filename: onegrep-health-api-openapi.yml
  format: yaml
  label: OneGrep Health API
  slug: onegrep-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-health-api-openapi.yml
- filename: onegrep-integrations-api-openapi.yml
  format: yaml
  label: OneGrep Integrations API
  slug: onegrep-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-integrations-api-openapi.yml
- filename: onegrep-policies-api-openapi.yml
  format: yaml
  label: OneGrep Policies API
  slug: onegrep-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-policies-api-openapi.yml
- filename: onegrep-providers-api-openapi.yml
  format: yaml
  label: OneGrep Providers API
  slug: onegrep-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-providers-api-openapi.yml
- filename: onegrep-sdk-api-openapi.yml
  format: yaml
  label: OneGrep SDK API
  slug: onegrep-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-sdk-api-openapi.yml
- filename: onegrep-search-api-openapi.yml
  format: yaml
  label: OneGrep Search API
  slug: onegrep-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-search-api-openapi.yml
- filename: onegrep-secrets-api-openapi.yml
  format: yaml
  label: OneGrep Secrets API
  slug: onegrep-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-secrets-api-openapi.yml
- filename: onegrep-servers-api-openapi.yml
  format: yaml
  label: OneGrep Servers API
  slug: onegrep-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-servers-api-openapi.yml
- filename: onegrep-strategy-api-openapi.yml
  format: yaml
  label: OneGrep Strategy API
  slug: onegrep-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-strategy-api-openapi.yml
- filename: onegrep-toolprints-api-openapi.yml
  format: yaml
  label: OneGrep Toolprints API
  slug: onegrep-toolprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-toolprints-api-openapi.yml
- filename: onegrep-tools-api-openapi.yml
  format: yaml
  label: OneGrep Tools API
  slug: onegrep-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-tools-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OneGrep Authentication
name_suffix: Authentication
oauth_flows: []
overview: OneGrep secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: OneGrep
provider_slug: onegrep
scheme_count: 2
schemes:
- in: header
  name: APIKeyHeader
  parameter: X-ONEGREP-API-KEY
  sources:
  - openapi/onegrep-openapi.yml
  type: apiKey
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/onegrep-openapi.yml
  type: http
slug: onegrep-authentication
source_filename: onegrep-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: openapi/onegrep-openapi.yml; https://github.com/toolprint/sdk-ts/blob/main/packages/toolprint-sdk/docs/apiSpec.md; https://github.com/OneGrep/typescript-sdk\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-ONEGREP-API-KEY\n  sources:\n  - openapi/onegrep-openapi.yml\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/onegrep-openapi.yml\ndocs: https://github.com/toolprint/sdk-ts/blob/main/packages/toolprint-sdk/docs/apiSpec.md\nenv_vars:\n- ONEGREP_API_KEY\n- ONEGREP_API_URL\nkey_issuance: 'The README says to obtain the API key from the CLI: `npx @onegrep/cli account`, then \"Show authentication status\". Sandbox access was by waitlist at onegrep.dev.'\nnotes: The SDK README describes \"JWT and API key-based authentication schemes\"; the spec declares X-ONEGREP-API-KEY (apiKey header) and HTTP bearer. GET\
  \ /api/v1/account/service-token and /api/v1/sdk/service-token\n  issue service tokens (read from the spec, not called).\n"
source_yaml_url: https://artifacts.apis.io/onegrep/authentication/onegrep-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- AI Agents
- MCP
- Tool Selection
- Developer Tools
- DevOps
- SDK
- Semantic Search
---
