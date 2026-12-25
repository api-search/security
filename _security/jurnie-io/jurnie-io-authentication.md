---
anonymous_access: false
api_key_in: []
api_specs:
- filename: jurnie-io-meetings-api-openapi.yml
  format: yaml
  label: Jurnie Meetings API
  slug: jurnie-io-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurnie-io/openapi/jurnie-io-meetings-api-openapi.yml
- filename: jurnie-io-memory-api-openapi.yml
  format: yaml
  label: Jurnie Memory API
  slug: jurnie-io-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurnie-io/openapi/jurnie-io-memory-api-openapi.yml
- filename: jurnie-io-teamspaces-api-openapi.yml
  format: yaml
  label: Jurnie Teamspaces API
  slug: jurnie-io-teamspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurnie-io/openapi/jurnie-io-teamspaces-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Jurnie Authentication
name_suffix: Authentication
oauth_flows: []
overview: Jurnie secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Jurnie
provider_slug: jurnie-io
scheme_count: 2
schemes:
- applies_to: Jurnie REST API (https://app.jurnie.io/api/v1/)
  header: 'Authorization: Bearer jrn_…'
  identity: Each API key belongs to one person and sees exactly what that person can see.
  key_prefix: jrn_
  max_active_keys: 10
  name: bearerAuth
  provisioning: API access is turned on per organization by Jurnie on request (support@jurnie.ai); keys are created in Settings → API keys.
  revocation: Revoke in Settings → API keys; anything using the key stops working immediately.
  scheme: bearer
  sources:
  - openapi/jurnie-io-openapi.yml
  - https://jurnie.ai/help/api-keys
  type: http
- applies_to: Jurnie MCP server (https://app.jurnie.io/mcp)
  description: Remote MCP clients register themselves (dynamic client registration) and the user signs in to Jurnie and clicks Allow; no API key or token is copied.
  discovery:
  - https://app.jurnie.io/.well-known/oauth-protected-resource
  - https://app.jurnie.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://app.jurnie.io/api/oauth/authorize/
      registrationUrl: https://app.jurnie.io/api/oauth/register/
      scopes:
        mcp:read: Read meetings, summaries, transcripts, teamspaces and memory
        mcp:write: Make changes the user could make in Jurnie
      tokenUrl: https://app.jurnie.io/api/oauth/token/
  grant_types:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  note: Flow details read from the two published well-known documents (GET, HTTP 200, 2026-12-25); scope descriptions paraphrase the MCP connector help page. Token/authorize/register endpoints were not called.
  pkce:
  - S256
  - plain
  sources:
  - https://jurnie.ai/help/mcp-connector
  - https://app.jurnie.io/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  - none
  type: oauth2
slug: jurnie-io-authentication
source_filename: jurnie-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/jurnie-io-openapi.yml\n- https://jurnie.ai/help/api-keys\n- https://jurnie.ai/help/mcp-connector\n- https://app.jurnie.io/.well-known/oauth-authorization-server\ndocs: https://jurnie.ai/help/api-keys\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  applies_to: Jurnie REST API (https://app.jurnie.io/api/v1/)\n  key_prefix: jrn_\n  header: 'Authorization: Bearer jrn_…'\n  provisioning: API access is turned on per organization by Jurnie on request (support@jurnie.ai); keys are created in Settings → API keys.\n  identity: Each API key belongs to one person and sees exactly what that person can see.\n  max_active_keys: 10\n  revocation: Revoke in Settings → API keys; anything using the key stops working immediately.\n  sources:\n  - openapi/jurnie-io-openapi.yml\n  - https://jurnie.ai/help/api-keys\n- name: mcpOAuth\n  type: oauth2\n  applies_to: Jurnie MCP server\
  \ (https://app.jurnie.io/mcp)\n  description: Remote MCP clients register themselves (dynamic client registration) and the user signs in to Jurnie and clicks Allow; no API key or token is copied.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.jurnie.io/api/oauth/authorize/\n      tokenUrl: https://app.jurnie.io/api/oauth/token/\n      registrationUrl: https://app.jurnie.io/api/oauth/register/\n      scopes:\n        mcp:read: Read meetings, summaries, transcripts, teamspaces and memory\n        mcp:write: Make changes the user could make in Jurnie\n  pkce: [S256, plain]\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [client_secret_post, client_secret_basic, none]\n  discovery:\n  - https://app.jurnie.io/.well-known/oauth-protected-resource\n  - https://app.jurnie.io/.well-known/oauth-authorization-server\n  note: Flow details read from the two published well-known documents (GET, HTTP 200, 2026-12-25); scope descriptions paraphrase\
  \ the MCP connector help page. Token/authorize/register endpoints were not called.\n  sources:\n  - https://jurnie.ai/help/mcp-connector\n  - https://app.jurnie.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/jurnie-io/authentication/jurnie-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Meetings
- Meeting Notes
- Transcription
- Artificial Intelligence
- AI Agents
- MCP
- Productivity
- CRM
---
