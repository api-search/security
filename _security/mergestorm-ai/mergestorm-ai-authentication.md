---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mergestorm-ai-account-api-openapi.yml
  format: yaml
  label: Mergestorm Account API
  slug: mergestorm-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-account-api-openapi.yml
- filename: mergestorm-ai-agents-api-openapi.yml
  format: yaml
  label: Mergestorm Agents API
  slug: mergestorm-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-agents-api-openapi.yml
- filename: mergestorm-ai-api-keys-api-openapi.yml
  format: yaml
  label: Mergestorm API keys API
  slug: mergestorm-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-api-keys-api-openapi.yml
- filename: mergestorm-ai-cli-sign-in-api-openapi.yml
  format: yaml
  label: Mergestorm CLI sign-in API
  slug: mergestorm-ai-cli-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-cli-sign-in-api-openapi.yml
- filename: mergestorm-ai-mcp-api-openapi.yml
  format: yaml
  label: Mergestorm MCP API
  slug: mergestorm-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-mcp-api-openapi.yml
- filename: mergestorm-ai-memories-api-openapi.yml
  format: yaml
  label: Mergestorm Memories API
  slug: mergestorm-ai-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-memories-api-openapi.yml
- filename: mergestorm-ai-merge-queue-api-openapi.yml
  format: yaml
  label: Mergestorm Merge queue API
  slug: mergestorm-ai-merge-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-merge-queue-api-openapi.yml
- filename: mergestorm-ai-pull-request-reviews-api-openapi.yml
  format: yaml
  label: Mergestorm Pull request reviews API
  slug: mergestorm-ai-pull-request-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-pull-request-reviews-api-openapi.yml
- filename: mergestorm-ai-pull-requests-and-issues-api-openapi.yml
  format: yaml
  label: Mergestorm Pull requests and issues API
  slug: mergestorm-ai-pull-requests-and-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-pull-requests-and-issues-api-openapi.yml
- filename: mergestorm-ai-reviews-api-openapi.yml
  format: yaml
  label: Mergestorm Reviews API
  slug: mergestorm-ai-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-reviews-api-openapi.yml
- filename: mergestorm-ai-settings-api-openapi.yml
  format: yaml
  label: Mergestorm Settings API
  slug: mergestorm-ai-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-settings-api-openapi.yml
- filename: mergestorm-ai-stacks-api-openapi.yml
  format: yaml
  label: Mergestorm Stacks API
  slug: mergestorm-ai-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-stacks-api-openapi.yml
- filename: mergestorm-ai-stormeval-api-openapi.yml
  format: yaml
  label: Mergestorm Storm Eval API
  slug: mergestorm-ai-stormeval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-stormeval-api-openapi.yml
- filename: mergestorm-ai-web-api-openapi.yml
  format: yaml
  label: Mergestorm Web API
  slug: mergestorm-ai-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mergestorm-ai/openapi/mergestorm-ai-web-api-openapi.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Mergestorm Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mergestorm secures its APIs with http and apiKey across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Mergestorm
provider_slug: mergestorm-ai
scheme_count: 5
schemes:
- bearerFormat: msk_live_
  description: Create a key in Settings → API keys and store it in MERGESTORM_API_KEY on your server. Keep keys out of browser code, logs and source control; revoke an exposed key in Settings.
  name: BearerAuth
  scheme: bearer
  type: http
- bearerFormat: msna_access_
  name: NativeAppBearer
  scheme: bearer
  type: http
- in: cookie
  name: SessionCookie
  parameter: cra_session_v2
  type: apiKey
- description: CSRF protection for cookie-authenticated mutations.
  in: header
  name: TrustedOrigin
  parameter: Origin
  type: apiKey
- description: Remote MCP at https://api.mergestorm.ai/api/v1/mcp accepts a bearer key or OAuth (OAuth 2.1 with PKCE per the spec's MCP authorize/token operations and protected-resource metadata). No scopes are documented.
  docs: https://mergestorm.ai/api/reference/mcp
  name: MCP OAuth
  type: oauth2
slug: mergestorm-ai-authentication
source_filename: mergestorm-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://mergestorm.ai/api/reference/authentication\n- https://mergestorm.ai/api/reference/clients\n- openapi/mergestorm-ai-openapi.yml\ndocs: https://mergestorm.ai/api/reference/authentication\nsummary:\n  types:\n  - http\n  - apiKey\n  primary: Bearer API key in the Authorization header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: msk_live_\n  description: Create a key in Settings → API keys and store it in MERGESTORM_API_KEY on your server. Keep keys\n    out of browser code, logs and source control; revoke an exposed key in Settings.\n- name: NativeAppBearer\n  type: http\n  scheme: bearer\n  bearerFormat: msna_access_\n- name: SessionCookie\n  type: apiKey\n  in: cookie\n  parameter: cra_session_v2\n- name: TrustedOrigin\n  type: apiKey\n  in: header\n  parameter: Origin\n  description: CSRF protection for cookie-authenticated mutations.\n- name: MCP OAuth\n  type: oauth2\n  description:\
  \ Remote MCP at https://api.mergestorm.ai/api/v1/mcp accepts a bearer key or OAuth (OAuth 2.1 with\n    PKCE per the spec's MCP authorize/token operations and protected-resource metadata). No scopes are documented.\n  docs: https://mergestorm.ai/api/reference/mcp\ncredential_prefixes:\n- msk_live_\n- msna_access_\nenv_var: MERGESTORM_API_KEY\ntest_mode: No test/sandbox keys documented.\n"
source_yaml_url: https://artifacts.apis.io/mergestorm-ai/authentication/mergestorm-ai-authentication.yml
summary_line: http/apiKey · 5 schemes
tags:
- Company
- AI Code Review
- AI Agents
- Pull Requests
- Continuous Integration
- Merge Queue
- GitHub
- Model Context Protocol
- Developer Tools
---
