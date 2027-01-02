---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: creatorscore-io-account-api-openapi.yml
  format: yaml
  label: CreatorScore Account API
  slug: creatorscore-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-account-api-openapi.yml
- filename: creatorscore-io-background-checks-api-openapi.yml
  format: yaml
  label: CreatorScore Background Checks API
  slug: creatorscore-io-background-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-background-checks-api-openapi.yml
- filename: creatorscore-io-creators-api-openapi.yml
  format: yaml
  label: CreatorScore Creators API
  slug: creatorscore-io-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-creators-api-openapi.yml
- filename: creatorscore-io-jobs-api-openapi.yml
  format: yaml
  label: CreatorScore Jobs API
  slug: creatorscore-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-jobs-api-openapi.yml
- filename: creatorscore-io-rate-card-api-openapi.yml
  format: yaml
  label: CreatorScore Rate Card API
  slug: creatorscore-io-rate-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-rate-card-api-openapi.yml
- filename: creatorscore-io-reports-api-openapi.yml
  format: yaml
  label: CreatorScore Reports API
  slug: creatorscore-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-reports-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: CreatorScore Authentication
name_suffix: Authentication
oauth_flows: []
overview: CreatorScore secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CreatorScore
provider_slug: creatorscore-io
scheme_count: 3
schemes:
- applies_to: CreatorScore API
  description: Tenant-scoped API key. Keys created with scope 'test' (prefix sk_test_) hit the same endpoints but return deterministic sandbox fixtures, nothing scraped, scored, charged, or written; every sandbox payload carries sandbox:true. Get one at https://creatorscore.io/signup/developer or https://creatorscore.io/account/api.
  in: header
  key_prefixes:
    live: sk_live_
    test: sk_test_
  key_scopes:
  - full
  - read-only
  - test
  name: ApiKeyAuth
  parameter: X-API-Key
  scope_note: Read-only keys can make cached lookups and job-status reads; queuing a fresh score needs a full-scope key (403 insufficient_scope).
  sources:
  - openapi/creatorscore-io-openapi.yml
  - https://creatorscore.io/api-docs
  type: apiKey
- applies_to: CreatorScore Attribution API
  description: Attribution API keys start with cs_live_ and are generated at /brand/attribution/setup.
  in: header
  key_prefixes:
    live: cs_live_
  name: AttributionApiKey
  parameter: x-api-key
  sources:
  - https://creatorscore.io/docs/attribution/api-reference
  type: apiKey
- applies_to: CreatorScore MCP Connector
  authorization_server: https://fxptvacnvmotwkiiqknb.supabase.co/auth/v1
  flow: authorization_code (browser sign-in and approval)
  name: MCPConnectorOAuth
  resource_metadata: https://creatorscore.io/.well-known/oauth-protected-resource
  sources:
  - https://creatorscore.io/mcp
  - https://creatorscore.io/.well-known/oauth-protected-resource
  type: oauth2
slug: creatorscore-io-authentication
source_filename: creatorscore-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://creatorscore.io/api-docs\ndocs: https://creatorscore.io/api-docs\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  applies_to: CreatorScore API\n  description: Tenant-scoped API key. Keys created with scope 'test' (prefix sk_test_) hit the same endpoints but\n    return deterministic sandbox fixtures, nothing scraped, scored, charged, or written; every sandbox payload carries\n    sandbox:true. Get one at https://creatorscore.io/signup/developer or https://creatorscore.io/account/api.\n  key_prefixes:\n    live: sk_live_\n    test: sk_test_\n  key_scopes:\n  - full\n  - read-only\n  - test\n  scope_note: Read-only keys can make cached lookups and job-status reads; queuing a fresh score needs a full-scope\n    key (403 insufficient_scope).\n  sources:\n  - openapi/creatorscore-io-openapi.yml\n  - https://creatorscore.io/api-docs\n\
  - name: AttributionApiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  applies_to: CreatorScore Attribution API\n  description: Attribution API keys start with cs_live_ and are generated at /brand/attribution/setup.\n  key_prefixes:\n    live: cs_live_\n  sources:\n  - https://creatorscore.io/docs/attribution/api-reference\n- name: MCPConnectorOAuth\n  type: oauth2\n  applies_to: CreatorScore MCP Connector\n  flow: authorization_code (browser sign-in and approval)\n  authorization_server: https://fxptvacnvmotwkiiqknb.supabase.co/auth/v1\n  resource_metadata: https://creatorscore.io/.well-known/oauth-protected-resource\n  sources:\n  - https://creatorscore.io/mcp\n  - https://creatorscore.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/creatorscore-io/authentication/creatorscore-io-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Company
- Influencer Marketing
- Creators
- Brand Safety
- Vetting
- Background Checks
- Trust Scores
- Attribution
- MCP
---
