---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: arihaan-ai-balance-api-openapi.yml
  format: yaml
  label: Arihaan Balance API
  slug: arihaan-ai-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-balance-api-openapi.yml
- filename: arihaan-ai-companies-api-openapi.yml
  format: yaml
  label: Arihaan Companies API
  slug: arihaan-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-companies-api-openapi.yml
- filename: arihaan-ai-export-api-openapi.yml
  format: yaml
  label: Arihaan Export API
  slug: arihaan-ai-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-export-api-openapi.yml
- filename: arihaan-ai-feed-api-openapi.yml
  format: yaml
  label: Arihaan Feed API
  slug: arihaan-ai-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-feed-api-openapi.yml
- filename: arihaan-ai-jobs-api-openapi.yml
  format: yaml
  label: Arihaan Jobs API
  slug: arihaan-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-jobs-api-openapi.yml
- filename: arihaan-ai-meta-api-openapi.yml
  format: yaml
  label: Arihaan Meta API
  slug: arihaan-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-meta-api-openapi.yml
- filename: arihaan-ai-people-api-openapi.yml
  format: yaml
  label: Arihaan People API
  slug: arihaan-ai-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-people-api-openapi.yml
- filename: arihaan-ai-profile-api-openapi.yml
  format: yaml
  label: Arihaan Profile API
  slug: arihaan-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-profile-api-openapi.yml
- filename: arihaan-ai-rates-api-openapi.yml
  format: yaml
  label: Arihaan Rates API
  slug: arihaan-ai-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-rates-api-openapi.yml
- filename: arihaan-ai-usage-api-openapi.yml
  format: yaml
  label: Arihaan Usage API
  slug: arihaan-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-usage-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Arihaan Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arihaan secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Arihaan
provider_slug: arihaan-ai
scheme_count: 3
schemes:
- description: Your API key
  name: bearer
  scheme: bearer
  sources:
  - openapi/arihaan-ai-jobs-openapi.yml
  - openapi/arihaan-ai-people-openapi.yml
  type: http
- in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/arihaan-ai-jobs-openapi.yml
  type: apiKey
- authorization_server_metadata: https://jobs-api.arihaan.ai/.well-known/oauth-authorization-server
  description: OAuth 2.1 with PKCE for AI apps connecting to https://jobs-api.arihaan.ai/mcp; dynamic client registration or a Client ID Metadata Document. Access tokens last 1 hour and refresh for 30 days.
  name: oauth2-mcp
  protected_resource_metadata: https://jobs-api.arihaan.ai/.well-known/oauth-protected-resource/mcp
  scopes:
  - jobs:read
  sources:
  - https://jobs.arihaan.ai/docs/authentication
  type: oauth2
slug: arihaan-ai-authentication
source_filename: arihaan-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/arihaan-ai-jobs-openapi.yml, openapi/arihaan-ai-people-openapi.yml ; https://jobs.arihaan.ai/docs/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Your API key\n  sources:\n  - openapi/arihaan-ai-jobs-openapi.yml\n  - openapi/arihaan-ai-people-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/arihaan-ai-jobs-openapi.yml\n- name: oauth2-mcp\n  type: oauth2\n  description: OAuth 2.1 with PKCE for AI apps connecting to https://jobs-api.arihaan.ai/mcp; dynamic client registration or a Client ID Metadata Document. Access tokens last 1 hour and refresh for 30 days.\n  authorization_server_metadata: https://jobs-api.arihaan.ai/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://jobs-api.arihaan.ai/.well-known/oauth-protected-resource/mcp\n\
  \  scopes:\n  - jobs:read\n  sources:\n  - https://jobs.arihaan.ai/docs/authentication\ndocs: https://jobs.arihaan.ai/docs/authentication\nkey_format:\n  prefix: mjd_live_\n  checksum: true\n  max_active_keys: 10\n  note: A key is shown once; only a hash is stored. A revoked key stops working within a minute.\n"
source_yaml_url: https://artifacts.apis.io/arihaan-ai/authentication/arihaan-ai-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Job
- Job Postings
- Labor Market Data
- Company Data
- People Data
- B2B Data
- MCP
- Recruiting
---
