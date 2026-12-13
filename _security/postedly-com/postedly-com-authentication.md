---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postedly-com-api-openapi.json
  format: json
  label: Postedly Send API API
  slug: postedly-send-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postedly-com/openapi/_original/postedly-com-api-openapi.json
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Postedly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Postedly declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Postedly
provider_slug: postedly-com
scheme_count: 1
schemes:
- authorize_url: https://postedly.com/oauth/authorize
  evidence: How AI agents and their clients get credentials for Postedly's MCP server and HTTP API.
  flows:
  - authorization_code
  - device_code
  how_to_obtain: Use a client_id metadata document (preferred) or dynamic client registration to obtain a public client_id, then perform the authorization code flow (send user to https://postedly.com/oauth/authorize) or the device code flow (POST https://postedly.com/oauth/device_authorization and poll https://postedly.com/oauth/token).
  name: Postedly OAuth2
  scopes:
  - orders:read
  - quotes:write
  - checkout:write
  - contacts:read
  - contacts:write
  - drafts:read
  - drafts:write
  type: oauth2
slug: postedly-com-authentication
source_filename: postedly-com-authentication.yml
source_heading: Authentication Profile
source_url: https://postedly.com/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://postedly.com/.well-known/oauth-authorization-server\nsources:\n- https://postedly.com/.well-known/oauth-authorization-server\n- https://postedly.com/.well-known/oauth-protected-resource/mcp/send\n- https://postedly.com/auth.md\n- https://postedly.com/agent-guide.md#start-with-the-connected-tools\nschemes:\n- type: oauth2\n  name: Postedly OAuth2\n  evidence: How AI agents and their clients get credentials for Postedly's MCP server and HTTP API.\n  flows:\n  - authorization_code\n  - device_code\n  authorize_url: https://postedly.com/oauth/authorize\n  scopes:\n  - orders:read\n  - quotes:write\n  - checkout:write\n  - contacts:read\n  - contacts:write\n  - drafts:read\n  - drafts:write\n  how_to_obtain: Use a client_id metadata document (preferred) or dynamic client registration to obtain a public client_id, then perform the authorization\n    code flow (send user to https://postedly.com/oauth/authorize)\
  \ or the device code flow (POST https://postedly.com/oauth/device_authorization\n    and poll https://postedly.com/oauth/token).\ndocs: https://postedly.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/postedly-com/authentication/postedly-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Mail
- Fax
- Artificial Intelligence
- Automation
---
