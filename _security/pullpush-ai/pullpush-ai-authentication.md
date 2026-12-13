---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pullpush-ai-openapi-generated.yml
  format: yaml
  label: PullPush API
  slug: pullpush-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pullpush-ai/openapi/_ae-authored/pullpush-ai-openapi-generated.yml
auth_types: []
description: Authentication methods for PullPush as documented on the provided pages.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: PullPush Authentication
name_suffix: Authentication
oauth_flows: []
overview: PullPush declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: PullPush
provider_slug: pullpush-ai
scheme_count: 3
schemes:
- evidence: PullPush speaks MCP over Streamable HTTP with OAuth 2.1 (PKCE).
  flows:
  - authorization_code
  how_to_obtain: User signs in on app.pullpush.ai and approves scopes on the consent screen; ChatGPT receives a JWT.
  name: OAuth 2.1 (PKCE)
  scopes:
  - openid
  - profile
  - email
  - mcp:read
  - mcp:write
  type: oauth2
- evidence: 'Authorization: Bearer pp_… API key'
  header: Authorization
  how_to_obtain: Generate a tenant API key in PullPush Settings → API Keys.
  location: header
  name: Tenant API Key (header)
  type: apiKey
- evidence: A tenant API key ( pp_… ) from Settings → API Keys (used as ?token= on install)
  header: token
  how_to_obtain: Generate a tenant API key in PullPush Settings → API Keys.
  location: query
  name: Tenant API Key (query)
  type: apiKey
slug: pullpush-ai-authentication
source_filename: pullpush-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://pullpush.ai/docs/chatgpt
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pullpush.ai/docs/chatgpt\nsources:\n- https://pullpush.ai/docs/chatgpt\n- https://pullpush.ai/docs/shopify\n- https://pullpush.ai/docs/wordpress\n- https://pullpush.ai/docs/security\ndescription: Authentication methods for PullPush as documented on the provided pages.\nschemes:\n- type: oauth2\n  name: OAuth 2.1 (PKCE)\n  evidence: PullPush speaks MCP over Streamable HTTP with OAuth 2.1 (PKCE).\n  flows:\n  - authorization_code\n  scopes:\n  - openid\n  - profile\n  - email\n  - mcp:read\n  - mcp:write\n  how_to_obtain: User signs in on app.pullpush.ai and approves scopes on the consent screen; ChatGPT receives a JWT.\n- type: apiKey\n  name: Tenant API Key (header)\n  evidence: 'Authorization: Bearer pp_… API key'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a tenant API key in PullPush Settings → API Keys.\n- type: apiKey\n  name: Tenant API\
  \ Key (query)\n  evidence: A tenant API key ( pp_… ) from Settings → API Keys (used as ?token= on install)\n  location: query\n  header: token\n  how_to_obtain: Generate a tenant API key in PullPush Settings → API Keys.\ndocs: https://pullpush.ai/docs/chatgpt\n"
source_yaml_url: https://artifacts.apis.io/pullpush-ai/authentication/pullpush-ai-authentication.yml
summary_line: 3 schemes
tags:
- Integration
- Artificial Intelligence
- Automation
- Data Sync
- Software-as-a-Service
---
