---
anonymous_access: false
api_key_in: []
api_specs:
- filename: captionpro-io-mcp-api-openapi.yml
  format: yaml
  label: CaptionPro MCP API
  slug: captionpro-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captionpro-io/openapi/captionpro-io-mcp-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CaptionPro Authentication
name_suffix: Authentication
oauth_flows: []
overview: CaptionPro secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CaptionPro
provider_slug: captionpro-io
scheme_count: 2
schemes:
- description: Access key created at https://captionpro.io/app/agents, shown once. "An access key (`cpk_…`) has both scopes. It works only on the MCP address." Used by coding agents, scripts and every client other than the Claude and ChatGPT apps.
  header: 'Authorization: Bearer cpk_YOUR_KEY'
  key_prefix: cpk_
  name: accessKey
  revocation: Revoke at https://captionpro.io/app/agents; the next call fails.
  scheme: bearer
  scopes:
  - media:read
  - media:write
  type: http
- authorization_server: https://captionpro.io/api/auth
  authorization_server_metadata: https://captionpro.io/.well-known/oauth-authorization-server/api/auth
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  description: Chat apps (Claude.ai, ChatGPT) sign in with OAuth. For Claude, "CaptionPro accepts only" Claude's OAuth client (CIMD); Automatic registration (DCR) and own client ID/secret are refused.
  dynamic_client_registration: false
  flows:
    authorizationCode:
      authorizationUrl: https://captionpro.io/api/auth/oauth2/authorize
      pkce: S256
      revocationUrl: https://captionpro.io/api/auth/oauth2/revoke
      tokenUrl: https://captionpro.io/api/auth/oauth2/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth
  protected_resource_metadata: https://captionpro.io/.well-known/oauth-protected-resource
  scopes:
  - media:read
  - media:write
  - offline_access
  token_endpoint_auth_methods:
  - none
  - private_key_jwt
  type: oauth2
slug: captionpro-io-authentication
source_filename: captionpro-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://captionpro.io/docs/connect.md\ndocs: https://captionpro.io/docs/connect.md\nsee_also:\n- https://captionpro.io/docs/permissions.md\napplies_to: https://captionpro.io/api/mcp\nnote: >-\n  Read from the docs and from the two OAuth discovery documents fetched with GET on 2026-12-24 (oauth-protected-resource\n  HTTP 200, oauth-authorization-server HTTP 200). The provider's OpenAPI (https://captionpro.io/openapi.json) declares the\n  accessKey bearer scheme only and describes OAuth in prose. A plain tools/list needs no token (anonymous POST answered\n  200 on 2026-12-30); calling a tool needs one.\nschemes:\n- name: accessKey\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer cpk_YOUR_KEY'\n  key_prefix: cpk_\n  description: >-\n    Access key created at https://captionpro.io/app/agents, shown once. \"An access key (`cpk_…`) has both scopes. It works\n    only on the MCP address.\" Used by coding agents, scripts\
  \ and every client other than the Claude and ChatGPT apps.\n  scopes: [media:read, media:write]\n  revocation: Revoke at https://captionpro.io/app/agents; the next call fails.\n- name: oauth\n  type: oauth2\n  description: >-\n    Chat apps (Claude.ai, ChatGPT) sign in with OAuth. For Claude, \"CaptionPro accepts only\" Claude's OAuth client (CIMD);\n    Automatic registration (DCR) and own client ID/secret are refused.\n  protected_resource_metadata: https://captionpro.io/.well-known/oauth-protected-resource\n  authorization_server: https://captionpro.io/api/auth\n  authorization_server_metadata: https://captionpro.io/.well-known/oauth-authorization-server/api/auth\n  flows:\n    authorizationCode:\n      authorizationUrl: https://captionpro.io/api/auth/oauth2/authorize\n      tokenUrl: https://captionpro.io/api/auth/oauth2/token\n      revocationUrl: https://captionpro.io/api/auth/oauth2/revoke\n      pkce: S256\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods:\
  \ [none, private_key_jwt]\n  client_id_metadata_document_supported: true\n  dynamic_client_registration: false\n  scopes: [media:read, media:write, offline_access]\n  bearer_methods: [header]\nfailures:\n  '401': bad or revoked key\n  '403': missing scope\n  '429': connection throttled, with Retry-After\n"
source_yaml_url: https://artifacts.apis.io/captionpro-io/authentication/captionpro-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Captions
- Subtitles
- Video
- Speech-to-Text
- Transcription
- MCP
- AI Agents
---
