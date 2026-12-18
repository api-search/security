---
anonymous_access: false
api_key_in: []
api_specs:
- filename: egoist-machines-academic-api-openapi.yml
  format: yaml
  label: Egoist Machines Academic API
  slug: egoist-machines-academic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-academic-api-openapi.yml
- filename: egoist-machines-agent-api-openapi.yml
  format: yaml
  label: Egoist Machines Agent API
  slug: egoist-machines-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-agent-api-openapi.yml
- filename: egoist-machines-models-api-openapi.yml
  format: yaml
  label: Egoist Machines Models API
  slug: egoist-machines-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-models-api-openapi.yml
- filename: egoist-machines-partner-api-openapi.yml
  format: yaml
  label: Egoist Machines Partner API
  slug: egoist-machines-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-partner-api-openapi.yml
- filename: egoist-machines-rewrites-api-openapi.yml
  format: yaml
  label: Egoist Machines Rewrites API
  slug: egoist-machines-rewrites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-rewrites-api-openapi.yml
- filename: egoist-machines-writes-api-openapi.yml
  format: yaml
  label: Egoist Machines Writes API
  slug: egoist-machines-writes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-writes-api-openapi.yml
auth_types:
- http
- oauth2
- openIdConnect
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Egoist Machines Authentication
name_suffix: Authentication
oauth_flows: []
overview: Egoist Machines secures its APIs with http, oauth2, and openIdConnect across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Egoist Machines
provider_slug: egoist-machines
scheme_count: 5
schemes:
- api: Ink API
  description: 'Ink API key from /app/api-keys. "Send `Authorization: Bearer $INK_API_KEY` on every REST request. New keys use `ink_live_` in production and `ink_test_` elsewhere". Keys require a paid subscription after trial; Unlimited accounts are exempt.'
  key_prefixes:
  - ink_live_
  - ink_test_
  name: Bearer
  scheme: bearer
  sources:
  - openapi/egoist-machines-ink-openapi.yml
  - https://ink.ego.ist/docs/api.md
  type: http
- api: Ink MCP server (https://ink.ego.ist/mcp)
  description: initialize and tools/list work without sign-in; tool calls need it. The only scope is ink.rewrite.
  discovery:
  - https://ink.ego.ist/.well-known/oauth-protected-resource
  - https://ink.ego.ist/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  name: InkMcpOAuth
  pkce: S256
  refresh_tokens: rotating
  registration:
  - dynamic client registration (DCR)
  - client ID metadata document
  scopes:
  - ink.rewrite
  sources:
  - https://ink.ego.ist/docs/mcp.md
  type: oauth2
- api: AI Passport Partner API
  bearerFormat: pp_ partner API key
  description: Server-to-server partner key for managed (private beta) partners; onboarding is managed.
  name: partnerKey
  scheme: bearer
  sources:
  - openapi/egoist-machines-passport-partner-openapi.yml
  type: http
- api: AI Passport Partner API
  bearerFormat: delegated OAuth access token
  name: delegatedBearer
  scheme: bearer
  sources:
  - openapi/egoist-machines-passport-partner-openapi.yml
  type: http
- api: Sign in with AI Passport
  description: Standard OpenID Connect sign-in; the same access token with the `memory` scope reads approved memory over MCP. Clients register via Client ID Metadata Documents (automatic admission for host-consistent clients); device authorization for headless agents.
  name: AIPassportOIDC
  scopes:
  - openid
  - profile
  - email
  - memory
  sources:
  - https://ego.ist/llms.mdx/sign-in
  - https://ego.ist/llms.mdx/changelog
  type: openIdConnect
slug: egoist-machines-authentication
source_filename: egoist-machines-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://ink.ego.ist/auth.md\ndocs: https://ink.ego.ist/docs/api.md\ndocs_additional:\n- https://ink.ego.ist/docs/mcp.md\n- https://ink.ego.ist/auth.md\n- https://ego.ist/llms.mdx/sign-in\n- https://ego.ist/llms.mdx/partners\nsummary:\n  types:\n  - http\n  - oauth2\n  - openIdConnect\nschemes:\n- name: Bearer\n  api: Ink API\n  type: http\n  scheme: bearer\n  description: 'Ink API key from /app/api-keys. \"Send `Authorization: Bearer $INK_API_KEY` on every REST request. New keys use `ink_live_` in production and `ink_test_` elsewhere\". Keys require a paid subscription after trial; Unlimited accounts are exempt.'\n  key_prefixes: [ink_live_, ink_test_]\n  sources:\n  - openapi/egoist-machines-ink-openapi.yml\n  - https://ink.ego.ist/docs/api.md\n- name: InkMcpOAuth\n  api: Ink MCP server (https://ink.ego.ist/mcp)\n  type: oauth2\n  flows: [authorization_code]\n  pkce: S256\n  registration: [dynamic client registration (DCR),\
  \ client ID metadata document]\n  refresh_tokens: rotating\n  scopes: [ink.rewrite]\n  discovery:\n  - https://ink.ego.ist/.well-known/oauth-protected-resource\n  - https://ink.ego.ist/.well-known/oauth-authorization-server\n  description: initialize and tools/list work without sign-in; tool calls need it. The only scope is ink.rewrite.\n  sources:\n  - https://ink.ego.ist/docs/mcp.md\n- name: partnerKey\n  api: AI Passport Partner API\n  type: http\n  scheme: bearer\n  bearerFormat: pp_ partner API key\n  description: Server-to-server partner key for managed (private beta) partners; onboarding is managed.\n  sources:\n  - openapi/egoist-machines-passport-partner-openapi.yml\n- name: delegatedBearer\n  api: AI Passport Partner API\n  type: http\n  scheme: bearer\n  bearerFormat: delegated OAuth access token\n  sources:\n  - openapi/egoist-machines-passport-partner-openapi.yml\n- name: AIPassportOIDC\n  api: Sign in with AI Passport\n  type: openIdConnect\n  description: Standard OpenID\
  \ Connect sign-in; the same access token with the `memory` scope reads approved memory over MCP. Clients register via Client ID Metadata Documents (automatic admission for host-consistent clients); device authorization for headless agents.\n  scopes: [openid, profile, email, memory]\n  sources:\n  - https://ego.ist/llms.mdx/sign-in\n  - https://ego.ist/llms.mdx/changelog\n"
source_yaml_url: https://artifacts.apis.io/egoist-machines/authentication/egoist-machines-authentication.yml
summary_line: http/oauth2/openIdConnect · 5 schemes
tags:
- Company
- Artificial Intelligence
- AI Writing
- Personal Context
- MCP
- Identity
- Y Combinator
---
