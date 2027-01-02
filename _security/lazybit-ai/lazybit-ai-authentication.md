---
anonymous_access: true
api_key_in: []
api_specs:
- filename: lazybit-ai-openapi-generated.yml
  format: yaml
  label: LazyBit Docs Search API
  slug: lazybit-docs-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybit-ai/openapi/_ae-authored/lazybit-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LazyBit Authentication
name_suffix: Authentication
oauth_flows: []
overview: LazyBit declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: LazyBit
provider_slug: lazybit-ai
scheme_count: 3
schemes:
- applies_to: https://dashboard.lazybit.ai/mcp
  authorization_url: https://dashboard.lazybit.ai/oauth/authorize
  bearer_methods:
  - header
  flows:
  - authorization_code
  - refresh_token
  issuer: https://dashboard.lazybit.ai
  name: LazyBit OAuth (account MCP server)
  pkce: S256
  registration_url: https://dashboard.lazybit.ai/oauth/register
  scopes:
  - setup
  - plan:read
  - agent:configure
  - translate:configure
  - analytics:read
  - conversations:read
  - bookings:read
  - openid
  - email
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  token_url: https://dashboard.lazybit.ai/oauth/token
  type: oauth2
  userinfo_url: https://dashboard.lazybit.ai/oauth/userinfo
- applies_to:
  - https://lazybit.ai/docs/mcp
  - https://lazybit.ai/docs/search
  - https://agent.lazybit.ai/mcp/site/{siteId}
  name: none (docs MCP server, docs search, agent-ready site MCP)
  type: none
- applies_to:
  - https://cdn.lazybit.ai/agent-sdk/v1/agent.js
  - https://cdn.lazybit.ai/sdk/v1/at.js
  in: script attribute
  name: Tenant ID + verified domain (browser SDKs)
  note: 'A public identifier, not a secret: the SDK runs only on domains added and verified under Dashboard -> Domains (https://lazybit.ai/developers/domains).'
  parameter: data-tenant-id
  type: apiKey
slug: lazybit-ai-authentication
source_filename: lazybit-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dashboard.lazybit.ai/.well-known/oauth-authorization-server; https://dashboard.lazybit.ai/.well-known/oauth-protected-resource; https://lazybit.ai/developers/security; https://lazybit.ai/connect-ai; https://lazybit.ai/developers/domains\ndocs: https://lazybit.ai/developers/security\nsummary: The account MCP server is an OAuth 2.1 protected resource (authorization code + PKCE S256, dynamic client registration, bearer token in the Authorization header); the owner or an admin approves the connection in the browser and can untick individual permissions. The docs MCP server and docs search are anonymous. The browser SDKs identify the account by a public data-tenant-id attribute and only run on domains verified by tag attribute, DNS TXT record or file.\nschemes:\n- name: LazyBit OAuth (account MCP server)\n  type: oauth2\n  applies_to: https://dashboard.lazybit.ai/mcp\n  issuer: https://dashboard.lazybit.ai\n  authorization_url:\
  \ https://dashboard.lazybit.ai/oauth/authorize\n  token_url: https://dashboard.lazybit.ai/oauth/token\n  registration_url: https://dashboard.lazybit.ai/oauth/register\n  userinfo_url: https://dashboard.lazybit.ai/oauth/userinfo\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  bearer_methods:\n  - header\n  scopes:\n  - setup\n  - plan:read\n  - agent:configure\n  - translate:configure\n  - analytics:read\n  - conversations:read\n  - bookings:read\n  - openid\n  - email\n- name: none (docs MCP server, docs search, agent-ready site MCP)\n  type: none\n  applies_to:\n  - https://lazybit.ai/docs/mcp\n  - https://lazybit.ai/docs/search\n  - https://agent.lazybit.ai/mcp/site/{siteId}\n- name: Tenant ID + verified domain (browser SDKs)\n  type: apiKey\n  in: script attribute\n  parameter: data-tenant-id\n  applies_to:\n  - https://cdn.lazybit.ai/agent-sdk/v1/agent.js\n  - https://cdn.lazybit.ai/sdk/v1/at.js\n\
  \  note: 'A public identifier, not a secret: the SDK runs only on domains added and verified under Dashboard -> Domains (https://lazybit.ai/developers/domains).'\n"
source_yaml_url: https://artifacts.apis.io/lazybit-ai/authentication/lazybit-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Chatbots
- Website Translation
- MCP
- Customer Service
- Localization
- JavaScript SDK
---
