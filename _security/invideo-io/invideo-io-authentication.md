---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: invideo Authentication
name_suffix: Authentication
oauth_flows: []
overview: invideo declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: invideo
provider_slug: invideo-io
scheme_count: 2
schemes:
- applies_to: https://mcp.invideo.io/mcp
  authorization_endpoint: https://invideo.io/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  device_authorization_endpoint: https://pro-api-auth.invideo.io/oauth/device/code
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  introspection_endpoint: https://pro-api-auth.invideo.io/oauth/introspect
  issuer: https://pro-api-auth.invideo.io
  name: invideoOAuth
  pkce:
  - S256
  registration_endpoint: https://pro-api-auth.invideo.io/oauth/register
  revocation_endpoint: https://pro-api-auth.invideo.io/oauth/revoke
  scopes:
  - mcp.full_access
  - openid
  - offline_access
  token_endpoint: https://pro-api-auth.invideo.io/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  type: oauth2
- applies_to: invideo CLI
  flow: browser sign-in (invideo auth login) or device code (INVIDEO_NO_BROWSER=1)
  name: cliDeviceSignIn
  note: Signs in the CLI only; does not sign in an MCP connection.
  type: oauth2
slug: invideo-io-authentication
source_filename: invideo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.invideo.io/account/sign-in.md\n- https://docs.invideo.io/api.md\n- https://mcp.invideo.io/.well-known/oauth-authorization-server\n- https://mcp.invideo.io/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.invideo.io/account/sign-in\napi_keys: false\nnote: There are no invideo API keys, by design. Every call runs as a signed-in person, in the workspaces they chose at sign-in. The CLI and the MCP server use separate\n  sign-ins.\nschemes:\n- name: invideoOAuth\n  type: oauth2\n  applies_to: https://mcp.invideo.io/mcp\n  issuer: https://pro-api-auth.invideo.io\n  authorization_endpoint: https://invideo.io/oauth/authorize\n  token_endpoint: https://pro-api-auth.invideo.io/oauth/token\n  device_authorization_endpoint: https://pro-api-auth.invideo.io/oauth/device/code\n  registration_endpoint: https://pro-api-auth.invideo.io/oauth/register\n  revocation_endpoint: https://pro-api-auth.invideo.io/oauth/revoke\n\
  \  introspection_endpoint: https://pro-api-auth.invideo.io/oauth/introspect\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n  scopes:\n  - mcp.full_access\n  - openid\n  - offline_access\n- name: cliDeviceSignIn\n  type: oauth2\n  applies_to: invideo CLI\n  flow: browser sign-in (invideo auth login) or device code (INVIDEO_NO_BROWSER=1)\n  note: Signs in the CLI only; does not sign in an MCP connection.\n"
source_yaml_url: https://artifacts.apis.io/invideo-io/authentication/invideo-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Video
- Video Editing
- Artificial Intelligence
- Generative AI
- MCP
- Agents
- CLI
---
