---
anonymous_access: false
api_key_in: []
api_specs:
- filename: getassistant-io-openapi-generated.yml
  format: yaml
  label: Assistant for Basecamp API
  slug: assistant-for-basecamp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getassistant-io/openapi/_ae-authored/getassistant-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Assistant for Basecamp Authentication
name_suffix: Authentication
oauth_flows: []
overview: Assistant for Basecamp declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Assistant for Basecamp
provider_slug: getassistant-io
scheme_count: 2
schemes:
- applies_to:
  - https://api.getassistant.io/accounts/WORKSPACE_ID
  - https://api.getassistant.io/mcp
  header: 'Authorization: Bearer afb_YOUR_TOKEN'
  name: API token
  notes:
  - A token belongs to one workspace and is either read-only or read and write.
  - Assistant stores only a hash and cannot show it again.
  - Each person can hold up to ten live tokens per workspace.
  - A revoke takes effect within a minute.
  scheme: bearer
  scopes:
  - read-only
  - read and write
  token_prefix: afb_
  type: http
- access_token_lifetime: Access tokens last fifteen minutes and the client renews them in the background
  applies_to:
  - https://api.getassistant.io/mcp
  authorization_endpoint: https://api.getassistant.io/oauth/authorize
  client_id_metadata_document_supported: true
  dynamic_client_registration: https://api.getassistant.io/oauth/register
  evidence: https://api.getassistant.io/.well-known/oauth-authorization-server (200, read anonymously; endpoints not called)
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: OAuth 2.1 (MCP clients)
  pkce: S256
  scopes:
  - read
  - write
  token_endpoint: https://api.getassistant.io/oauth/token
  type: oauth2
slug: getassistant-io-authentication
source_filename: getassistant-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://getassistant.io/api/\n- https://getassistant.io/mcp/\n- https://api.getassistant.io/.well-known/oauth-authorization-server\ndocs: https://getassistant.io/api/\nsummary: REST routes take a workspace-scoped bearer token (prefix afb_) created on the dashboard, read-only or read-and-write,\n  acting with the creating user's role; the MCP endpoint is additionally an OAuth 2.1 resource server.\nschemes:\n- name: API token\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer afb_YOUR_TOKEN'\n  token_prefix: afb_\n  scopes:\n  - read-only\n  - read and write\n  applies_to:\n  - https://api.getassistant.io/accounts/WORKSPACE_ID\n  - https://api.getassistant.io/mcp\n  notes:\n  - A token belongs to one workspace and is either read-only or read and write.\n  - Assistant stores only a hash and cannot show it again.\n  - Each person can hold up to ten live tokens per workspace.\n  - A revoke takes effect within a\
  \ minute.\n- name: OAuth 2.1 (MCP clients)\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  dynamic_client_registration: https://api.getassistant.io/oauth/register\n  authorization_endpoint: https://api.getassistant.io/oauth/authorize\n  token_endpoint: https://api.getassistant.io/oauth/token\n  scopes:\n  - read\n  - write\n  client_id_metadata_document_supported: true\n  access_token_lifetime: Access tokens last fifteen minutes and the client renews them in the background\n  applies_to:\n  - https://api.getassistant.io/mcp\n  evidence: https://api.getassistant.io/.well-known/oauth-authorization-server (200, read anonymously; endpoints not called)\n"
source_yaml_url: https://artifacts.apis.io/getassistant-io/authentication/getassistant-io-authentication.yml
summary_line: 2 schemes
tags:
- Basecamp
- Project Management
- Browser Extension
- Kanban
- Custom Fields
- Automation
- MCP
- Productivity
---
