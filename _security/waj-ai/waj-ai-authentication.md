---
anonymous_access: true
api_key_in: []
api_specs:
- filename: waj-ai-a2a-api-openapi.yml
  format: yaml
  label: WAJ A2a API
  slug: waj-ai-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-a2a-api-openapi.yml
- filename: waj-ai-blog-api-openapi.yml
  format: yaml
  label: WAJ Blog API
  slug: waj-ai-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-blog-api-openapi.yml
- filename: waj-ai-blog-markdown-api-openapi.yml
  format: yaml
  label: WAJ Blog Markdown API
  slug: waj-ai-blog-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-blog-markdown-api-openapi.yml
- filename: waj-ai-blog-search-api-openapi.yml
  format: yaml
  label: WAJ Blog Search API
  slug: waj-ai-blog-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-blog-search-api-openapi.yml
- filename: waj-ai-docs-markdown-api-openapi.yml
  format: yaml
  label: WAJ Docs Markdown API
  slug: waj-ai-docs-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-docs-markdown-api-openapi.yml
- filename: waj-ai-docs-search-api-openapi.yml
  format: yaml
  label: WAJ Docs Search API
  slug: waj-ai-docs-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-docs-search-api-openapi.yml
- filename: waj-ai-docs-sidebar-api-openapi.yml
  format: yaml
  label: WAJ Docs Sidebar API
  slug: waj-ai-docs-sidebar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-docs-sidebar-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: WAJ Authentication
name_suffix: Authentication
oauth_flows: []
overview: WAJ declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: WAJ
provider_slug: waj-ai
scheme_count: 3
schemes:
- applies_to: https://mcp.waj.ai/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.waj.ai/authorize
      refreshUrl: https://mcp.waj.ai/token
      tokenUrl: https://mcp.waj.ai/token
  issuer: https://mcp.waj.ai
  name: waj-mcp-oauth
  note: Only AI apps on WAJ's supported list (Claude, ChatGPT, Claude Code, Cursor) are accepted, per https://waj.ai/ai-connectors.
  pkce:
  - S256
  registration_endpoint: https://mcp.waj.ai/register
  revocation_endpoint: https://mcp.waj.ai/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  - private_key_jwt
  type: oauth2
- applies_to: https://waj.ai/api
  authorization_servers:
  - https://waj.ai
  name: waj-site-api-bearer
  note: Advertised by https://waj.ai/.well-known/oauth-protected-resource (scopes read:blog, read:docs, read:api, write:blog, write:docs); the published OpenAPI marks its read operations as open and documents no authenticated operations.
  scheme: bearer
  type: http
- applies_to:
  - https://book.mcp.waj.ai/mcp
  - GET https://waj.ai/api/docs-*
  - GET https://waj.ai/api/blog*
  name: none
  note: initialize and tools/list answered 200 without credentials on 2026-12-24.
  type: none
slug: waj-ai-authentication
source_filename: waj-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://mcp.waj.ai/.well-known/oauth-authorization-server\n- https://mcp.waj.ai/.well-known/oauth-protected-resource/mcp\n- https://waj.ai/.well-known/oauth-protected-resource\n- https://waj.ai/ai-connectors\ndocs: https://waj.ai/docs/ai-features/ai-connectors\nsummary: The public content API (waj.ai/api/*) declares no securityScheme and its GET operations answer anonymously. The WAJ MCP connector at mcp.waj.ai uses OAuth 2.x authorization code with PKCE (S256), dynamic client registration and client ID metadata documents; users sign in with their WAJ account and the AI app acts with their WAJ role. The booking MCP at book.mcp.waj.ai is unauthenticated.\nschemes:\n- name: waj-mcp-oauth\n  type: oauth2\n  applies_to: https://mcp.waj.ai/mcp\n  issuer: https://mcp.waj.ai\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.waj.ai/authorize\n      tokenUrl: https://mcp.waj.ai/token\n      refreshUrl: https://mcp.waj.ai/token\n\
  \  pkce:\n  - S256\n  registration_endpoint: https://mcp.waj.ai/register\n  revocation_endpoint: https://mcp.waj.ai/revoke\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  - private_key_jwt\n  bearer_methods:\n  - header\n  note: Only AI apps on WAJ's supported list (Claude, ChatGPT, Claude Code, Cursor) are accepted, per https://waj.ai/ai-connectors.\n- name: waj-site-api-bearer\n  type: http\n  scheme: bearer\n  applies_to: https://waj.ai/api\n  authorization_servers:\n  - https://waj.ai\n  note: Advertised by https://waj.ai/.well-known/oauth-protected-resource (scopes read:blog, read:docs, read:api, write:blog, write:docs); the published OpenAPI marks its read operations as open and documents no authenticated operations.\n- name: none\n  type: none\n  applies_to:\n  - https://book.mcp.waj.ai/mcp\n  - GET https://waj.ai/api/docs-*\n  - GET https://waj.ai/api/blog*\n  note: initialize and tools/list\
  \ answered 200 without credentials on 2026-12-24.\n"
source_yaml_url: https://artifacts.apis.io/waj-ai/authentication/waj-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Salon
- Booking
- Point-of-Sale
- Business Management
- MCP
- A2A
- Healthcare
- Middle East
---
