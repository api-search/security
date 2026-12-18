---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: hera-video-files-api-openapi.yml
  format: yaml
  label: Hera Files API
  slug: hera-video-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hera-video/openapi/hera-video-files-api-openapi.yml
- filename: hera-video-videos-api-openapi.yml
  format: yaml
  label: Hera Videos API
  slug: hera-video-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hera-video/openapi/hera-video-videos-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Hera Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hera secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Hera
provider_slug: hera-video
scheme_count: 3
schemes:
- applies_to: REST API (https://api.hera.video/v1)
  description: Your API key for authenticating requests.
  docs_quote: All API requests must include your API key, either as a bearer token or in the `x-api-key` HTTP header.
  in: header
  key_issuance: Generate an API key in the developer settings (https://app.hera.video/settings/developers). The docs also state "API keys can be obtained on request."
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/hera-video-openapi.yml
  - https://docs.hera.video/api-reference/introduction
  type: apiKey
- description: 'The same API key sent as `Authorization: Bearer YOUR_API_KEY`. Documented for both the REST API and the MCP server (headless use); not declared in the OpenAPI securitySchemes.'
  name: BearerApiKey
  scheme: bearer
  sources:
  - https://docs.hera.video/api-reference/introduction
  - https://docs.hera.video/mcp-server
  type: http
- applies_to: MCP server (https://mcp.hera.video/mcp)
  description: OAuth 2.1 sign-in with a Hera account for interactive MCP clients. The server publishes Protected Resource Metadata (RFC 9728) at https://mcp.hera.video/.well-known/oauth-protected-resource/mcp; clients identify with a Client ID Metadata Document or register dynamically (RFC 7591). Unauthenticated HTTP requests get 401 with a WWW-Authenticate challenge naming the resource metadata and scopes.
  name: HeraMcpOAuth
  scopes:
  - read
  - write
  - offline_access
  sources:
  - https://docs.hera.video/mcp-server
  token_handling: Tokens and codes are stored hashed; refresh tokens rotate on every use and a reused one revokes its successor.
  type: oauth2
slug: hera-video-authentication
source_filename: hera-video-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.hera.video/api-reference/introduction\ndocs: https://docs.hera.video/api-reference/introduction\ndocs_additional:\n- https://docs.hera.video/mcp-server\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Your API key for authenticating requests.\n  applies_to: REST API (https://api.hera.video/v1)\n  docs_quote: All API requests must include your API key, either as a bearer token or in the `x-api-key` HTTP header.\n  key_issuance: Generate an API key in the developer settings (https://app.hera.video/settings/developers). The docs also state \"API keys can be obtained on request.\"\n  sources:\n  - openapi/hera-video-openapi.yml\n  - https://docs.hera.video/api-reference/introduction\n- name: BearerApiKey\n  type: http\n  scheme: bearer\n  description: 'The same API key sent as `Authorization:\
  \ Bearer YOUR_API_KEY`. Documented for both the REST API and the MCP server (headless use); not declared in the OpenAPI securitySchemes.'\n  sources:\n  - https://docs.hera.video/api-reference/introduction\n  - https://docs.hera.video/mcp-server\n- name: HeraMcpOAuth\n  type: oauth2\n  applies_to: MCP server (https://mcp.hera.video/mcp)\n  description: OAuth 2.1 sign-in with a Hera account for interactive MCP clients. The server publishes Protected Resource Metadata (RFC 9728) at https://mcp.hera.video/.well-known/oauth-protected-resource/mcp; clients identify with a Client ID Metadata Document or register dynamically (RFC 7591). Unauthenticated HTTP requests get 401 with a WWW-Authenticate challenge naming the resource metadata and scopes.\n  scopes:\n  - read\n  - write\n  - offline_access\n  token_handling: Tokens and codes are stored hashed; refresh tokens rotate on every use and a reused one revokes its successor.\n  sources:\n  - https://docs.hera.video/mcp-server\nnotes: API keys\
  \ carry every scope (per the MCP docs); revoke them from Settings -> MCP in the Hera app. The OpenAPI declares only the x-api-key header scheme.\n"
source_yaml_url: https://artifacts.apis.io/hera-video/authentication/hera-video-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- Video
- Motion Graphics
- Generative AI
- Design
- MCP
---
