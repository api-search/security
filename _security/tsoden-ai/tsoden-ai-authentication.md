---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: tsoden-ai-aeo-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau AEO API
  slug: tsoden-ai-aeo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-aeo-api-openapi.yml
- filename: tsoden-ai-analytics-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Analytics API
  slug: tsoden-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-analytics-api-openapi.yml
- filename: tsoden-ai-aso-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau ASO API
  slug: tsoden-ai-aso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-aso-api-openapi.yml
- filename: tsoden-ai-clients-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Clients API
  slug: tsoden-ai-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-clients-api-openapi.yml
- filename: tsoden-ai-competitors-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Competitors API
  slug: tsoden-ai-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-competitors-api-openapi.yml
- filename: tsoden-ai-health-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Health API
  slug: tsoden-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-health-api-openapi.yml
- filename: tsoden-ai-indexing-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Indexing API
  slug: tsoden-ai-indexing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-indexing-api-openapi.yml
- filename: tsoden-ai-jobs-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Jobs API
  slug: tsoden-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-jobs-api-openapi.yml
- filename: tsoden-ai-keywords-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Keywords API
  slug: tsoden-ai-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-keywords-api-openapi.yml
- filename: tsoden-ai-learning-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Learning API
  slug: tsoden-ai-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-learning-api-openapi.yml
- filename: tsoden-ai-mcp-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau MCP API
  slug: tsoden-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-mcp-api-openapi.yml
- filename: tsoden-ai-messaging-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Messaging API
  slug: tsoden-ai-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-messaging-api-openapi.yml
- filename: tsoden-ai-publicsearchapi-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Public Search API
  slug: tsoden-ai-publicsearchapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-publicsearchapi-api-openapi.yml
- filename: tsoden-ai-serp-surface-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau SERP Surface API
  slug: tsoden-ai-serp-surface-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-serp-surface-api-openapi.yml
- filename: tsoden-ai-strategy-assistant-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Strategy Assistant API
  slug: tsoden-ai-strategy-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-strategy-assistant-api-openapi.yml
- filename: tsoden-ai-utility-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Utility API
  slug: tsoden-ai-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-utility-api-openapi.yml
- filename: tsoden-ai-analytics-reports-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Analytics Reports API
  slug: tsoden-ai-analytics-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-analytics-reports-api-openapi.yml
- filename: tsoden-ai-api-keys-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau API Keys API
  slug: tsoden-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-api-keys-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: TsoDen AI Bureau Authentication
name_suffix: Authentication
oauth_flows: []
overview: TsoDen AI Bureau secures its APIs with apiKey and http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: TsoDen AI Bureau
provider_slug: tsoden-ai
scheme_count: 4
schemes:
- description: 'Named API key created in Account → API Keys. Include as: X-API-Key: sk-YOUR_KEY'
  in: header
  name: apiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/tsoden-ai-openapi.yml
  type: apiKey
- description: 'Named API key (sk-…) or legacy user token. Include as: Authorization: Bearer sk-YOUR_KEY'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/tsoden-ai-openapi.yml
  type: http
- description: Flask session cookie (used by browser-based endpoints)
  in: cookie
  name: sessionAuth
  parameter: session
  sources:
  - openapi/tsoden-ai-openapi.yml
  type: apiKey
- applies_to: https://serp.tsoden.ai/mcp
  client_id_metadata_document_supported: true
  dynamic_client_registration: https://serp.tsoden.ai/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://serp.tsoden.ai/oauth/authorize
      tokenUrl: https://serp.tsoden.ai/oauth/token
  name: mcpOAuth
  pkce: S256
  scopes:
  - mcp
  - openid
  - email
  - profile
  - offline_access
  sources:
  - https://serp.tsoden.ai/.well-known/oauth-authorization-server
  type: oauth2
slug: tsoden-ai-authentication
source_filename: tsoden-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://serp.tsoden.ai/public/api/docs\n- openapi/tsoden-ai-openapi.yml\n- https://serp.tsoden.ai/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Named API key created in Account → API Keys. Include as: X-API-Key: sk-YOUR_KEY'\n  sources:\n  - openapi/tsoden-ai-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Named API key (sk-…) or legacy user token. Include as: Authorization: Bearer sk-YOUR_KEY'\n  sources:\n  - openapi/tsoden-ai-openapi.yml\n- name: sessionAuth\n  type: apiKey\n  in: cookie\n  parameter: session\n  description: Flask session cookie (used by browser-based endpoints)\n  sources:\n  - openapi/tsoden-ai-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl:\
  \ https://serp.tsoden.ai/oauth/authorize\n      tokenUrl: https://serp.tsoden.ai/oauth/token\n  pkce: S256\n  dynamic_client_registration: https://serp.tsoden.ai/oauth/register\n  client_id_metadata_document_supported: true\n  scopes:\n  - mcp\n  - openid\n  - email\n  - profile\n  - offline_access\n  applies_to: https://serp.tsoden.ai/mcp\n  sources:\n  - https://serp.tsoden.ai/.well-known/oauth-authorization-server\ndocs: https://serp.tsoden.ai/public/api/docs\nnotes: 'Docs: X-API-Key: sk-... recommended; Authorization: Bearer sk-... accepted for REST compatibility. API keys are named, revocable, stored hashed, raw value shown once. The free MCP server https://serp.tsoden.ai/mcp/free\n  needs no authentication.'\n"
source_yaml_url: https://artifacts.apis.io/tsoden-ai/authentication/tsoden-ai-authentication.yml
summary_line: apiKey/http · 4 schemes
tags:
- Company
- SEO
- Answer Engine Optimization
- Rank Tracking
- AI Visibility
- MCP
- Analytics
- Marketing
---
