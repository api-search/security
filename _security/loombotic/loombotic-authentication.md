---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Loombotic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Loombotic secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Loombotic
provider_slug: loombotic
scheme_count: 1
schemes:
- applies_to: https://mcp.loombotic.com/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  description: 'Docs: "Your agent signs in once in your browser with your Loombotic account, so you paste no key or password into it, and it can edit only while you have the editor open." Claude Code signs in with `claude mcp login loombotic-harness`; Codex opens a browser sign-in after `codex mcp add`.'
  discovery:
  - method: probed
    status: 200
    url: https://mcp.loombotic.com/.well-known/oauth-protected-resource
  - method: probed
    status: 200
    url: https://mcp.loombotic.com/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.loombotic.com/oauth/authorize
      revocationUrl: https://mcp.loombotic.com/oauth/revoke
      tokenUrl: https://mcp.loombotic.com/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  jwks_uri: https://mcp.loombotic.com/.well-known/jwks.json
  name: loombotic-mcp-oauth
  pkce: S256
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: loombotic-authentication
source_filename: loombotic-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://loombotic.com/resources/mcp.md\ndocs: https://loombotic.com/resources/mcp\nsummary:\n  types:\n  - oauth2\nschemes:\n- name: loombotic-mcp-oauth\n  type: oauth2\n  applies_to: https://mcp.loombotic.com/mcp\n  description: 'Docs: \"Your agent signs in once in your browser with your Loombotic account, so you paste no\n    key or password into it, and it can edit only while you have the editor open.\" Claude Code signs in with\n    `claude mcp login loombotic-harness`; Codex opens a browser sign-in after `codex mcp add`.'\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.loombotic.com/oauth/authorize\n      tokenUrl: https://mcp.loombotic.com/oauth/token\n      revocationUrl: https://mcp.loombotic.com/oauth/revoke\n  pkce: S256\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [none]\n  client_id_metadata_document_supported: true\n  bearer_methods: [header]\n  discovery:\n\
  \  - url: https://mcp.loombotic.com/.well-known/oauth-protected-resource\n    status: 200\n    method: probed\n  - url: https://mcp.loombotic.com/.well-known/oauth-authorization-server\n    status: 200\n    method: probed\n  jwks_uri: https://mcp.loombotic.com/.well-known/jwks.json\napi_keys: none documented\nnote: No REST API exists; this is the auth profile of the remote Harness MCP server. Values above are read\n  from the two well-known documents (GET only); the authorize/token endpoints were not called.\n"
source_yaml_url: https://artifacts.apis.io/loombotic/authentication/loombotic-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Wire Harnesses
- Manufacturing
- Electronics
- Hardware
- Instant Quoting
- MCP
---
