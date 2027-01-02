---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mindmap-io-attachments-api-openapi.yml
  format: yaml
  label: mindmap.io Attachments API
  slug: mindmap-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-attachments-api-openapi.yml
- filename: mindmap-io-feedback-api-openapi.yml
  format: yaml
  label: mindmap.io Feedback API
  slug: mindmap-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-feedback-api-openapi.yml
- filename: mindmap-io-generation-api-openapi.yml
  format: yaml
  label: mindmap.io Generation API
  slug: mindmap-io-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-generation-api-openapi.yml
- filename: mindmap-io-maps-api-openapi.yml
  format: yaml
  label: mindmap.io Maps API
  slug: mindmap-io-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-maps-api-openapi.yml
- filename: mindmap-io-nodes-api-openapi.yml
  format: yaml
  label: mindmap.io Nodes API
  slug: mindmap-io-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-nodes-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: mindmap.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: mindmap.io secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: mindmap.io
provider_slug: mindmap-io
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: 'A long-lived personal access token (PAT) generated once in settings and sent as `Authorization: Bearer <token>`. The token acts as its user; revoking it (regenerating) immediately rejects further calls.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/mindmap-io-openapi.yml
  - https://mindmap.io/auth.md
  type: http
- authorizationUrl: https://mindmap.io/app/authorize
  client_authentication: none (public clients)
  client_id_metadata_document_supported: true
  description: Documented in auth.md and the authorization server metadata; protects the hosted MCP server at https://mindmap.io/mcp. Not declared in the OpenAPI securitySchemes.
  flow: authorizationCode
  grants:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: required, S256 only
  refresh_tokens: rotating; replaying a spent refresh token or code revokes the connection
  registrationUrl: https://mindmap.io/api/oauth/register
  resource_indicator: https://mindmap.io/mcp
  revocation_endpoint: null
  scopes:
  - read
  - write
  - offline_access
  sources:
  - https://mindmap.io/auth.md
  - https://mindmap.io/.well-known/oauth-authorization-server
  - https://mindmap.io/.well-known/oauth-protected-resource
  tokenUrl: https://mindmap.io/api/oauth/token
  type: oauth2
slug: mindmap-io-authentication
source_filename: mindmap-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mindmap.io/auth.md\ndocs: https://mindmap.io/auth.md\nsummary:\n  types:\n  - http\n  - oauth2\n  recommended: oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'A long-lived personal access token (PAT) generated once in settings and sent as `Authorization:\n    Bearer <token>`. The token acts as its user; revoking it (regenerating) immediately rejects further calls.'\n  sources:\n  - openapi/mindmap-io-openapi.yml\n  - https://mindmap.io/auth.md\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: required, S256 only\n  client_authentication: none (public clients)\n  authorizationUrl: https://mindmap.io/app/authorize\n  tokenUrl: https://mindmap.io/api/oauth/token\n  registrationUrl: https://mindmap.io/api/oauth/register\n  grants:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - read\n  - write\n  - offline_access\n  resource_indicator:\
  \ https://mindmap.io/mcp\n  client_id_metadata_document_supported: true\n  refresh_tokens: rotating; replaying a spent refresh token or code revokes the connection\n  revocation_endpoint: null\n  description: Documented in auth.md and the authorization server metadata; protects the hosted MCP server at https://mindmap.io/mcp.\n    Not declared in the OpenAPI securitySchemes.\n  sources:\n  - https://mindmap.io/auth.md\n  - https://mindmap.io/.well-known/oauth-authorization-server\n  - https://mindmap.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/mindmap-io/authentication/mindmap-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Mind Mapping
- Artificial Intelligence
- Productivity
- MCP
- Agents
- Knowledge Management
---
