---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: BaseEdge Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: BaseEdge Labs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: BaseEdge Labs
provider_slug: baseedgelabs-ai
scheme_count: 2
schemes:
- applies_to:
  - https://baseedgelabs.ai/mcp
  - https://baseedgelabs.ai/store/mcp
  description: Catalog and Store MCP servers need no sign-in ("Nothing to sign in to").
  name: none
  type: none
- applies_to:
  - https://app.baseedgelabs.ai/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  dynamic_client_registration: https://app.baseedgelabs.ai/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.baseedgelabs.ai/authorize
      refreshUrl: https://app.baseedgelabs.ai/oauth/token
      scopes:
        mcp:read: Read presets the account may see
        offline_access: Refresh tokens
      tokenUrl: https://app.baseedgelabs.ai/oauth/token
  issuer: https://app.baseedgelabs.ai
  name: BaseEdge Labs Account OAuth
  note: 'Docs: "To keep your account safe, only AI apps we know can connect to it." A connection unused for 30 days ends by itself; connected apps can be disconnected from the account security page.'
  pkce:
  - S256
  protected_resource_metadata: https://app.baseedgelabs.ai/.well-known/oauth-protected-resource/mcp
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  - private_key_jwt
  type: oauth2
slug: baseedgelabs-ai-authentication
source_filename: baseedgelabs-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: BaseEdge Labs authentication\ngenerated: '2026-12-24'\nmethod: probed\nsource:\n- https://baseedgelabs.ai/connect\n- https://app.baseedgelabs.ai/.well-known/oauth-authorization-server\n- https://app.baseedgelabs.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://baseedgelabs.ai/connect\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://baseedgelabs.ai/mcp\n  - https://baseedgelabs.ai/store/mcp\n  description: Catalog and Store MCP servers need no sign-in (\"Nothing to sign in to\").\n- name: BaseEdge Labs Account OAuth\n  type: oauth2\n  applies_to:\n  - https://app.baseedgelabs.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.baseedgelabs.ai/authorize\n      tokenUrl: https://app.baseedgelabs.ai/oauth/token\n      refreshUrl: https://app.baseedgelabs.ai/oauth/token\n      scopes:\n        mcp:read: Read presets the account may see\n        offline_access: Refresh tokens\n  pkce:\n  - S256\n  dynamic_client_registration:\
  \ https://app.baseedgelabs.ai/oauth/register\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  - private_key_jwt\n  bearer_methods:\n  - header\n  issuer: https://app.baseedgelabs.ai\n  protected_resource_metadata: https://app.baseedgelabs.ai/.well-known/oauth-protected-resource/mcp\n  note: 'Docs: \"To keep your account safe, only AI apps we know can connect to it.\" A connection unused for 30 days ends by itself; connected apps can be disconnected from the account security page.'\n"
source_yaml_url: https://artifacts.apis.io/baseedgelabs-ai/authentication/baseedgelabs-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Trading
- TradingView
- Trading Strategies
- MCP
- Browser Extension
- Fintech
---
