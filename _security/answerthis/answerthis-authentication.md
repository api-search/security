---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: answerthis-api-keys-api-openapi.yml
  format: yaml
  label: AnswerThis API keys API
  slug: answerthis-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-api-keys-api-openapi.yml
- filename: answerthis-papers-and-uploads-api-openapi.yml
  format: yaml
  label: AnswerThis Papers and uploads API
  slug: answerthis-papers-and-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-papers-and-uploads-api-openapi.yml
- filename: answerthis-research-refreshes-api-openapi.yml
  format: yaml
  label: AnswerThis Research refreshes API
  slug: answerthis-research-refreshes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-research-refreshes-api-openapi.yml
- filename: answerthis-review-executions-api-openapi.yml
  format: yaml
  label: AnswerThis Review executions API
  slug: answerthis-review-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-review-executions-api-openapi.yml
- filename: answerthis-reviews-api-openapi.yml
  format: yaml
  label: AnswerThis Reviews API
  slug: answerthis-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-reviews-api-openapi.yml
- filename: answerthis-screening-and-extraction-jobs-api-openapi.yml
  format: yaml
  label: AnswerThis Screening and extraction jobs API
  slug: answerthis-screening-and-extraction-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-screening-and-extraction-jobs-api-openapi.yml
- filename: answerthis-screening-decisions-and-snapshots-api-openapi.yml
  format: yaml
  label: AnswerThis Screening decisions and snapshots API
  slug: answerthis-screening-decisions-and-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-screening-decisions-and-snapshots-api-openapi.yml
- filename: answerthis-usage-api-openapi.yml
  format: yaml
  label: AnswerThis Usage API
  slug: answerthis-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-usage-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: AnswerThis Authentication
name_suffix: Authentication
oauth_flows: []
overview: AnswerThis secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AnswerThis
provider_slug: answerthis
scheme_count: 4
schemes:
- description: atk_live_ or atk_test_ API key; authorization-header credentials never fall back to a cookie.
  name: ApiKeyBearer
  scheme: bearer
  sources:
  - openapi/answerthis-openapi.yml
  type: http
- description: Existing AnswerThis MCP OAuth access token. Required scopes are specified by x-required-scopes or x-required-scopes-by-resource.
  name: OAuthBearer
  scheme: bearer
  sources:
  - openapi/answerthis-openapi.yml
  type: http
- description: Existing authenticated web session; required for API-key management. Existing cookie/CSRF configuration applies.
  in: cookie
  name: WebSession
  parameter: access_token_cookie
  sources:
  - openapi/answerthis-openapi.yml
  type: apiKey
- client_id_metadata_document_supported: true
  dynamic_client_registration: https://api.answerthis.io/oauth/mcp/register
  flows:
    authorizationCode:
      authorizationUrl: https://api.answerthis.io/oauth/mcp/authorize
      refreshUrl: https://api.answerthis.io/oauth/mcp/token
      tokenUrl: https://api.answerthis.io/oauth/mcp/token
  name: AnswerThis MCP OAuth
  pkce: S256
  revocation: https://api.answerthis.io/oauth/mcp/revoke
  sources:
  - https://api.answerthis.io/.well-known/oauth-authorization-server (HTTP 200, 2026-12-09)
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: answerthis-authentication
source_filename: answerthis-authentication.yml
source_heading: Authentication Profile
source_url: https://app.answerthis.io/api-docs
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://app.answerthis.io/api-docs\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - cookie\nschemes:\n- name: ApiKeyBearer\n  type: http\n  scheme: bearer\n  description: atk_live_ or atk_test_ API key; authorization-header credentials never fall back to a cookie.\n  sources:\n  - openapi/answerthis-openapi.yml\n- name: OAuthBearer\n  type: http\n  scheme: bearer\n  description: Existing AnswerThis MCP OAuth access token. Required scopes are specified by x-required-scopes or x-required-scopes-by-resource.\n  sources:\n  - openapi/answerthis-openapi.yml\n- name: WebSession\n  type: apiKey\n  in: cookie\n  parameter: access_token_cookie\n  description: Existing authenticated web session; required for API-key management. Existing cookie/CSRF configuration applies.\n  sources:\n  - openapi/answerthis-openapi.yml\n- name: AnswerThis MCP OAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl:\
  \ https://api.answerthis.io/oauth/mcp/authorize\n      tokenUrl: https://api.answerthis.io/oauth/mcp/token\n      refreshUrl: https://api.answerthis.io/oauth/mcp/token\n  pkce: S256\n  dynamic_client_registration: https://api.answerthis.io/oauth/mcp/register\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods:\n  - none\n  revocation: https://api.answerthis.io/oauth/mcp/revoke\n  sources:\n  - https://api.answerthis.io/.well-known/oauth-authorization-server (HTTP 200, 2026-12-09)\ndocs: https://app.answerthis.io/api-docs#description/introduction\nsources:\n- https://app.answerthis.io/api-docs\n- openapi/answerthis-openapi.yml\n- https://api.answerthis.io/.well-known/oauth-authorization-server\nkey_prefixes:\n  live: atk_live_\n  test: atk_test_\nkey_management: Create and manage keys in AnswerThis under API & MCP → API Keys.\n"
source_yaml_url: https://artifacts.apis.io/answerthis/authentication/answerthis-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- Research
- Academic Research
- Artificial Intelligence
- Literature Review
- Systematic Review
- Citations
- MCP
---
