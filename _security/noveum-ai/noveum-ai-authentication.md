---
anonymous_access: false
api_key_in:
- header
- cookie
api_specs:
- filename: noveum-ai-openapi.yml
  format: yaml
  label: Noveum API
  slug: noveum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noveum-ai/openapi/noveum-ai-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Noveum Authentication
name_suffix: Authentication
oauth_flows: []
overview: Noveum secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Noveum
provider_slug: noveum-ai
scheme_count: 3
schemes:
- description: Organization API key created under Organization Settings -> API Keys, sent as Authorization Bearer. Keys are bound to one organization; a key with an assigned role receives that role's permissions, a role-less key inherits the creating user's organization permissions.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/noveum-ai-openapi.yml
  - https://noveum.ai/en/docs/platform/rest-api-reference
  type: http
- description: API Key authentication via cookie
  in: cookie
  name: apiKeyCookie
  parameter: apiKeyCookie
  sources:
  - openapi/noveum-ai-openapi.yml
  type: apiKey
- authorization_server_metadata: https://noveum.ai/.well-known/oauth-authorization-server
  description: OAuth 2.1 access tokens issued by Noveum (authorization code + PKCE, RFC 7591 dynamic client registration) also use the Bearer header; scopes noveum.read, noveum.write, noveum.execute narrow access further. Primarily used by MCP clients.
  name: oauth2
  protected_resource_metadata: https://noveum.ai/.well-known/oauth-protected-resource/api/mcp
  sources:
  - https://noveum.ai/en/docs/platform/rest-api-reference
  - https://noveum.ai/en/docs/platform/mcp-server-reference
  type: oauth2
slug: noveum-ai-authentication
source_filename: noveum-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://noveum.ai/en/docs/platform/rest-api-reference\ndocs: https://noveum.ai/en/docs/platform/rest-api-reference\nsummary:\n  types: [apiKey, http, oauth2]\n  api_key_in: [header, cookie]\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Organization API key created under Organization Settings -> API Keys, sent as Authorization Bearer. Keys are bound to one organization; a key with an assigned role receives that role's permissions, a role-less key inherits the creating user's organization permissions.\n  sources: [openapi/noveum-ai-openapi.yml, https://noveum.ai/en/docs/platform/rest-api-reference]\n- name: apiKeyCookie\n  type: apiKey\n  in: cookie\n  parameter: apiKeyCookie\n  description: API Key authentication via cookie\n  sources: [openapi/noveum-ai-openapi.yml]\n- name: oauth2\n  type: oauth2\n  description: OAuth 2.1 access tokens issued by Noveum (authorization code + PKCE, RFC 7591 dynamic\
  \ client registration) also use the Bearer header; scopes noveum.read, noveum.write, noveum.execute narrow access further. Primarily used by MCP clients.\n  authorization_server_metadata: https://noveum.ai/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://noveum.ai/.well-known/oauth-protected-resource/api/mcp\n  sources: [https://noveum.ai/en/docs/platform/rest-api-reference, https://noveum.ai/en/docs/platform/mcp-server-reference]\n"
source_yaml_url: https://artifacts.apis.io/noveum-ai/authentication/noveum-ai-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- Evaluation
- Observability
- Enterprise
---
