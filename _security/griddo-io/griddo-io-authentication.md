---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Griddo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Griddo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Griddo
provider_slug: griddo-io
scheme_count: 3
schemes:
- applies_to: https://ax.mcp.griddo.io/mcp
  evidence: https://docs.griddo.io/mcp/ax-docs-mcp/
  name: none
  type: none
- applies_to: https://mcp.griddo.io/mcp
  authorization_endpoint: https://auth.griddo.io/oauth2/auth
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flow: authorization_code
  issuer: https://auth.griddo.io
  name: griddo-oauth
  pkce: S256
  registration_endpoint: https://auth.griddo.io/oauth2/register
  revocation_endpoint: https://auth.griddo.io/oauth2/revoke
  scopes:
  - mcp:read
  - mcp:write
  type: oauth2
- applies_to: https://api.atlas.griddo.io/mcp/
  authorization_servers:
  - https://api.atlas.griddo.io/mcp
  name: atlas-oauth
  scopes:
  - mcp:tools
  - mcp:resources
  type: oauth2
slug: griddo-io-authentication
source_filename: griddo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.griddo.io/.well-known/oauth-protected-resource/mcp ; https://auth.griddo.io/.well-known/oauth-authorization-server ; https://docs.griddo.io/mcp/\ndocs: https://docs.griddo.io/mcp/conectar/\nsummary: The AX Docs MCP is anonymous. The Griddo DXP MCP uses OAuth 2.0 authorization code with PKCE against auth.griddo.io (user signs in with their Griddo account and approves read or read+write), discovered via RFC 9728 protected-resource metadata. The University Atlas MCP is also OAuth-protected. The REST API is described on griddo.io/technology as secured with JWT but has no public reference.\nschemes:\n- name: none\n  type: none\n  applies_to: https://ax.mcp.griddo.io/mcp\n  evidence: https://docs.griddo.io/mcp/ax-docs-mcp/\n- name: griddo-oauth\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  issuer: https://auth.griddo.io\n  authorization_endpoint: https://auth.griddo.io/oauth2/auth\n  registration_endpoint:\
  \ https://auth.griddo.io/oauth2/register\n  revocation_endpoint: https://auth.griddo.io/oauth2/revoke\n  client_id_metadata_document_supported: true\n  scopes:\n  - mcp:read\n  - mcp:write\n  applies_to: https://mcp.griddo.io/mcp\n  bearer_methods:\n  - header\n- name: atlas-oauth\n  type: oauth2\n  applies_to: https://api.atlas.griddo.io/mcp/\n  authorization_servers:\n  - https://api.atlas.griddo.io/mcp\n  scopes:\n  - mcp:tools\n  - mcp:resources\n"
source_yaml_url: https://artifacts.apis.io/griddo-io/authentication/griddo-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Content Management
- Headless CMS
- Digital Experience Platform
- Higher Education
- MCP
- Universities
---
