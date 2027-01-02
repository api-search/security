---
anonymous_access: true
api_key_in: []
api_specs:
- filename: demopage-io-account-api-openapi.yml
  format: yaml
  label: DemoPage Account API
  slug: demopage-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-account-api-openapi.yml
- filename: demopage-io-connections-api-openapi.yml
  format: yaml
  label: DemoPage Connections API
  slug: demopage-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-connections-api-openapi.yml
- filename: demopage-io-d-api-openapi.yml
  format: yaml
  label: DemoPage D API
  slug: demopage-io-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-d-api-openapi.yml
- filename: demopage-io-demos-api-openapi.yml
  format: yaml
  label: DemoPage Demos API
  slug: demopage-io-demos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-demos-api-openapi.yml
- filename: demopage-io-events-api-openapi.yml
  format: yaml
  label: DemoPage Events API
  slug: demopage-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-events-api-openapi.yml
- filename: demopage-io-leads-api-openapi.yml
  format: yaml
  label: DemoPage Leads API
  slug: demopage-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-leads-api-openapi.yml
- filename: demopage-io-mcp-api-openapi.yml
  format: yaml
  label: DemoPage MCP API
  slug: demopage-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-mcp-api-openapi.yml
- filename: demopage-io-members-api-openapi.yml
  format: yaml
  label: DemoPage Members API
  slug: demopage-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-members-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: DemoPage Authentication
name_suffix: Authentication
oauth_flows: []
overview: DemoPage secures its APIs with http and oauth2 across 6 declared security schemes, as derived from its OpenAPI definitions.
provider_name: DemoPage
provider_slug: demopage-io
scheme_count: 6
schemes:
- description: Account API key issued on the Account page. Prefix dp_live_.
  docs_quote: 'REST API: the owner makes a key in the portal under Demo settings, Connect your CRM, and sends it as `Authorization: Bearer dp_live_…`. ... A key is shown once, can be revoked, and is revoked by a password reset.'
  key_prefix: dp_live_
  name: bearer
  scheme: bearer
  sources:
  - openapi/demopage-io-openapi.yml
  - https://demopage.io/auth.md
  type: http
- description: A leads key made in the portal under Demo settings, Connect your CRM. Prefix dp_key_. 120 lead reads a minute per account, across its keys and AI tools. A password reset revokes the keys that person made, and so does taking them off the account.
  key_prefix: dp_key_
  max_keys_per_account: 5
  name: leadsKey
  scheme: bearer
  sources:
  - openapi/demopage-io-openapi.yml
  - https://demopage.io/llms-full.txt
  type: http
- alternate_header: x-demopage-key
  description: 'Per-demo-link intake key for POST https://app.demopage.io/api/d/<link>/prepare, sent as `Authorization: Bearer dp_in_…` or `x-demopage-key`.'
  key_prefix: dp_in_
  name: intakeKey
  scheme: bearer
  sources:
  - https://demopage.io/auth.md
  type: http
- applies_to: https://app.demopage.io/mcp
  description: 'Vendor MCP server https://app.demopage.io/mcp uses "Sign in with DemoPage" -- OAuth 2.1 authorization code with PKCE (S256 only), refresh tokens, Dynamic Client Registration and Client ID Metadata Documents. Scope `demopage`. Access token sent as `Authorization: Bearer <token>`. Revocation at https://app.demopage.io/oauth/revoke. Without a token the server answers initialize, tools/list, prompts/list and resources/list; a tool call answers 401 with a WWW-Authenticate header pointing at the metadata.'
  flows:
  - authorizationCode
  name: mcpOAuth
  pkce: S256
  scopes:
  - demopage
  sources:
  - https://demopage.io/auth.md
  - https://demopage.io/docs/mcp.md
  type: oauth2
- description: Agent sign-in by email -- once the person confirms, the poll answers an access_token (1 hour, scope `demopage`) and an identity_assertion (30 days); no refresh token. Documented in auth.md; not exercised.
  name: emailAgentSignIn
  scopes:
  - demopage
  sources:
  - https://demopage.io/auth.md
  type: oauth2
- description: Zero-auth public MCP server at https://app.demopage.io/mcp/public (no sign-in or API key).
  name: none-public-mcp
  sources:
  - https://demopage.io/llms-full.txt
  type: none
slug: demopage-io-authentication
source_filename: demopage-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://demopage.io/auth.md\ndocs: https://demopage.io/auth.md\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Account API key issued on the Account page. Prefix dp_live_.\n  docs_quote: \"REST API: the owner makes a key in the portal under Demo settings, Connect your CRM, and sends it as `Authorization: Bearer dp_live_…`. ... A key is shown once, can be revoked, and is revoked by a password reset.\"\n  key_prefix: dp_live_\n  sources:\n  - openapi/demopage-io-openapi.yml\n  - https://demopage.io/auth.md\n- name: leadsKey\n  type: http\n  scheme: bearer\n  description: A leads key made in the portal under Demo settings, Connect your CRM. Prefix dp_key_. 120 lead reads a minute per account, across its keys and AI tools. A password reset revokes the keys that person made, and so does taking them off the account.\n  key_prefix: dp_key_\n  max_keys_per_account:\
  \ 5\n  sources:\n  - openapi/demopage-io-openapi.yml\n  - https://demopage.io/llms-full.txt\n- name: intakeKey\n  type: http\n  scheme: bearer\n  description: \"Per-demo-link intake key for POST https://app.demopage.io/api/d/<link>/prepare, sent as `Authorization: Bearer dp_in_…` or `x-demopage-key`.\"\n  key_prefix: dp_in_\n  alternate_header: x-demopage-key\n  sources:\n  - https://demopage.io/auth.md\n- name: mcpOAuth\n  type: oauth2\n  description: >-\n    Vendor MCP server https://app.demopage.io/mcp uses \"Sign in with DemoPage\" -- OAuth 2.1 authorization code with PKCE (S256 only), refresh tokens, Dynamic Client Registration and Client ID Metadata Documents. Scope `demopage`. Access token sent as `Authorization: Bearer <token>`. Revocation at https://app.demopage.io/oauth/revoke. Without a token the server answers initialize, tools/list, prompts/list and resources/list; a tool call answers 401 with a WWW-Authenticate header pointing at the metadata.\n  flows: [authorizationCode]\n\
  \  pkce: S256\n  scopes: [demopage]\n  applies_to: https://app.demopage.io/mcp\n  sources:\n  - https://demopage.io/auth.md\n  - https://demopage.io/docs/mcp.md\n- name: emailAgentSignIn\n  type: oauth2\n  description: >-\n    Agent sign-in by email -- once the person confirms, the poll answers an access_token (1 hour, scope `demopage`) and an identity_assertion (30 days); no refresh token. Documented in auth.md; not exercised.\n  scopes: [demopage]\n  sources:\n  - https://demopage.io/auth.md\n- name: none-public-mcp\n  type: none\n  description: Zero-auth public MCP server at https://app.demopage.io/mcp/public (no sign-in or API key).\n  sources:\n  - https://demopage.io/llms-full.txt\n"
source_yaml_url: https://artifacts.apis.io/demopage-io/authentication/demopage-io-authentication.yml
summary_line: http/oauth2 · 6 schemes
tags:
- Company
- AI Agents
- Product Demos
- Sales
- Lead Generation
- Software-as-a-Service
- MCP
---
