---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: aico.works Authentication
name_suffix: Authentication
oauth_flows: []
overview: aico.works declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: aico.works
provider_slug: aico-works
scheme_count: 1
schemes:
- applies_to: https://aico.works/mcp
  audience: https://aico.works/mcp
  authorization_endpoint: https://aico.works/api/auth/mcp/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  pkce: S256
  registration_endpoint: https://aico.works/api/auth/mcp/register
  revocation_endpoint: https://aico.works/api/auth/mcp/revoke
  token_endpoint: https://aico.works/api/auth/mcp/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: aico-works-authentication
source_filename: aico-works-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://aico.works/mcp-server.md\n- https://aico.works/.well-known/oauth-protected-resource\n- https://aico.works/.well-known/oauth-authorization-server\ndocs: https://aico.works/mcp-server\nschemes:\n- name: mcpOAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://aico.works/api/auth/mcp/authorize\n  token_endpoint: https://aico.works/api/auth/mcp/token\n  registration_endpoint: https://aico.works/api/auth/mcp/register\n  revocation_endpoint: https://aico.works/api/auth/mcp/revoke\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  audience: https://aico.works/mcp\n  bearer_methods:\n  - header\n  applies_to: https://aico.works/mcp\nsummary:\n  api_keys: none (\"There are no API keys for now. Connections use OAuth only.\")\n  non_interactive: false\n  note: Endpoints\
  \ read from the published OAuth authorization-server metadata; none were called.\n"
source_yaml_url: https://artifacts.apis.io/aico-works/authentication/aico-works-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Assistant
- Artificial Intelligence
- MCP
- Research
- Reporting
- Productivity
- Automation
---
