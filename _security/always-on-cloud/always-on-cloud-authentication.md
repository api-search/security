---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication in AlwaysOn Memory supports OAuth 2.1 (PKCE, DCR) and workspace‑scoped connection keys.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AlwaysOn Memory Authentication
name_suffix: Authentication
oauth_flows: []
overview: AlwaysOn Memory declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AlwaysOn Memory
provider_slug: always-on-cloud
scheme_count: 2
schemes:
- evidence: 'AlwaysOn Memory supports two MCP auth methods over HTTPS: OAuth 2.1 (PKCE S256, Dynamic Client Registration, rotating refresh tokens) for browser-approved apps, and workspace-scoped `awm_` connection keys for editors and CLIs.'
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Use the browser‑approved OAuth 2.1 flow with PKCE and dynamic client registration as described in the OAuth 2.1 documentation.
  location: header
  name: OAuth 2.1
  scopes:
  - mcp:access
  - offline_access
  - openid
  - profile
  - email
  type: http-bearer
- evidence: 'AlwaysOn Memory supports two MCP auth methods over HTTPS: OAuth 2.1 (PKCE S256, Dynamic Client Registration, rotating refresh tokens) for browser-approved apps, and workspace-scoped `awm_` connection keys for editors and CLIs.'
  header: Authorization
  how_to_obtain: Create a workspace‑scoped connection key (`awm_...`) in the AlwaysOn dashboard; the key is shown once at creation and stored in client config or environment variable.
  location: header
  name: Connection Key
  type: http-bearer
slug: always-on-cloud-authentication
source_filename: always-on-cloud-authentication.yml
source_heading: Authentication Profile
source_url: https://always-on.cloud/docs/concepts/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://always-on.cloud/docs/concepts/authentication.md\nsources:\n- https://always-on.cloud/docs/concepts/authentication.md\n- https://always-on.cloud/guides/chatgpt-mcp-oauth-dcr-custom-connector.md\n- https://always-on.cloud/docs/concepts/authentication\n- https://always-on.cloud/docs/clients/chatgpt\ndescription: Authentication in AlwaysOn Memory supports OAuth 2.1 (PKCE, DCR) and workspace‑scoped connection keys.\nschemes:\n- type: http-bearer\n  name: OAuth 2.1\n  evidence: 'AlwaysOn Memory supports two MCP auth methods over HTTPS: OAuth 2.1 (PKCE S256, Dynamic Client Registration, rotating refresh tokens)\n    for browser-approved apps, and workspace-scoped `awm_` connection keys for editors and CLIs.'\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  scopes:\n  - mcp:access\n  - offline_access\n  - openid\n  - profile\n  - email\n  how_to_obtain:\
  \ Use the browser‑approved OAuth 2.1 flow with PKCE and dynamic client registration as described in the OAuth 2.1 documentation.\n- type: http-bearer\n  name: Connection Key\n  evidence: 'AlwaysOn Memory supports two MCP auth methods over HTTPS: OAuth 2.1 (PKCE S256, Dynamic Client Registration, rotating refresh tokens)\n    for browser-approved apps, and workspace-scoped `awm_` connection keys for editors and CLIs.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a workspace‑scoped connection key (`awm_...`) in the AlwaysOn dashboard; the key is shown once at creation and stored\n    in client config or environment variable.\ndocs: https://always-on.cloud/docs/concepts/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/always-on-cloud/authentication/always-on-cloud-authentication.yml
summary_line: 2 schemes
tags:
- AI Agents
- Memory
- MCP
- Developer Tools
- Knowledge Management
- OAuth
- Collaboration
---
