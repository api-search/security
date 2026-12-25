---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: HypeDesk Authentication
name_suffix: Authentication
oauth_flows: []
overview: HypeDesk declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: HypeDesk
provider_slug: hypedesk-io
scheme_count: 1
schemes:
- applies_to: https://hypedesk.io/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  dynamic_client_registration: https://hypedesk.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://hypedesk.io/oauth/authorize
      refreshUrl: https://hypedesk.io/oauth/token
      scopes:
        mcp: Access to the HypeDesk MCP server
      tokenUrl: https://hypedesk.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://hypedesk.io
  name: oauth2
  pkce: S256
  revocation_endpoint: https://hypedesk.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: hypedesk-io-authentication
source_filename: hypedesk-io-authentication.yml
source_heading: Authentication Profile
source_url: https://hypedesk.io/agents.md
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://hypedesk.io/.well-known/oauth-authorization-server\ndocs: https://hypedesk.io/agents.md\nsources:\n- https://hypedesk.io/agents.md\n- https://hypedesk.io/.well-known/oauth-protected-resource\n- https://hypedesk.io/.well-known/oauth-authorization-server\nnote: 'HypeDesk publishes no OpenAPI; this profile covers the remote MCP server (https://hypedesk.io/mcp).\n  Docs: \"OAuth 2.1 with dynamic client registration and PKCE. There is no API key to paste.\" Values below\n  read from the published RFC 9728 / RFC 8414 metadata documents (GET only); no auth endpoint was called.'\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://hypedesk.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://hypedesk.io/oauth/authorize\n      tokenUrl: https://hypedesk.io/oauth/token\n      refreshUrl: https://hypedesk.io/oauth/token\n      scopes:\n        mcp: Access to the HypeDesk MCP server\n  pkce: S256\n\
  \  dynamic_client_registration: https://hypedesk.io/oauth/register\n  client_id_metadata_document_supported: true\n  revocation_endpoint: https://hypedesk.io/oauth/revoke\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  grant_types: [authorization_code, refresh_token]\n  bearer_methods: [header]\n  issuer: https://hypedesk.io\napi_keys: false\ndisconnect: https://hypedesk.io/dashboard#assistants\n"
source_yaml_url: https://artifacts.apis.io/hypedesk-io/authentication/hypedesk-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketing
- Product Launch
- Startups
- Directories
- MCP
- AI Agents
- Growth
---
