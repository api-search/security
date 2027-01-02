---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Gizmo Analytics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gizmo Analytics declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Gizmo Analytics
provider_slug: gizmoanalytics-io
scheme_count: 2
schemes:
- authorization_endpoint: https://gizmoanalytics.io/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://gizmoanalytics.io
  name: oauth2
  note: 'Read from the provider''s RFC 8414 / RFC 9728 metadata (endpoints not called). Docs: "The IDE auto-discovers the auth server and opens a browser tab."'
  pkce: S256
  registration_endpoint: https://gizmoanalytics.io/oauth/register
  revocation_endpoint: https://gizmoanalytics.io/oauth/revoke
  scopes:
  - analytics:read
  - analytics:write
  token_endpoint: https://gizmoanalytics.io/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- in: header
  name: admin-api-key
  note: 'Terms section 7: "Gizmo''s MCP server lets your AI assistant (Claude, Cursor, etc.) read and write your workspace data using an admin API key you generate." Header name not documented publicly.'
  type: apiKey
slug: gizmoanalytics-io-authentication
source_filename: gizmoanalytics-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://gizmoanalytics.io/.well-known/oauth-authorization-server\n- https://gizmoanalytics.io/.well-known/oauth-protected-resource\n- https://gizmoanalytics.io/en/mcp-analytics\n- https://gizmoanalytics.io/en/terms\ndocs: https://gizmoanalytics.io/en/mcp-analytics\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  issuer: https://gizmoanalytics.io\n  authorization_endpoint: https://gizmoanalytics.io/oauth/authorize\n  token_endpoint: https://gizmoanalytics.io/oauth/token\n  registration_endpoint: https://gizmoanalytics.io/oauth/register\n  revocation_endpoint: https://gizmoanalytics.io/oauth/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  scopes:\n  - analytics:read\n  - analytics:write\n  bearer_methods:\n  - header\n  note: 'Read from the provider''s RFC 8414 / RFC 9728 metadata\
  \ (endpoints not called). Docs: \"The IDE auto-discovers the auth server and opens a browser tab.\"'\n- name: admin-api-key\n  type: apiKey\n  in: header\n  note: 'Terms section 7: \"Gizmo''s MCP server lets your AI assistant (Claude, Cursor, etc.) read and write your workspace data using an admin API key you generate.\" Header name not documented publicly.'\n"
source_yaml_url: https://artifacts.apis.io/gizmoanalytics-io/authentication/gizmoanalytics-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Analytics
- Web Analytics
- Privacy
- Cookieless
- MCP
- AI Agents
- Google Analytics Alternative
---
