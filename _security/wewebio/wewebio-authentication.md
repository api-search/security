---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: WeWeb Authentication
name_suffix: Authentication
oauth_flows: []
overview: WeWeb declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: WeWeb
provider_slug: wewebio
scheme_count: 2
schemes:
- authorization_url: https://api.weweb.io/v2/oauth/authorize
  bearer_methods:
  - header
  evidence: 'Docs: on first use the client opens a browser window to sign in to WeWeb and authorize access; RFC 9728 metadata at /.well-known/oauth-protected-resource/v1/mcp names https://api.weweb.io as authorization server.'
  flows:
  - authorization_code
  name: WeWeb MCP OAuth
  pkce: S256
  registration_url: https://api.weweb.io/v2/oauth/register
  revocation_url: https://api.weweb.io/v2/oauth/revoke
  scopes:
  - mcp:write
  surface: https://ai-api.weweb.io/v1/mcp
  token_endpoint_auth_methods:
  - none
  token_url: https://api.weweb.io/v2/oauth/token
  type: oauth2
- evidence: 'Docs: when your project has Project key endpoints or views, the exported OpenAPI file declares the X-API-Key header they need. This authenticates APIs that WeWeb customers build, not a WeWeb platform API.'
  header: X-API-Key
  in: header
  name: Project API key (customer apps)
  surface: endpoints and table views of a customer-built WeWeb backend (per project)
  type: apiKey
slug: wewebio-authentication
source_filename: wewebio-authentication.yml
source_heading: Authentication Profile
source_url: https://ai-api.weweb.io/.well-known/oauth-protected-resource/v1/mcp
source_yaml: "name: WeWeb authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.weweb.io/weweb-mcp/installing-weweb-mcp.html\nsources:\n- https://ai-api.weweb.io/.well-known/oauth-protected-resource/v1/mcp\n- https://api.weweb.io/.well-known/oauth-authorization-server\n- https://www.weweb.io/changelog/project-api-keys-api-documentation\n- https://docs.weweb.io/database-and-apis/api-workflows/api-documentation.html\nschemes:\n- name: WeWeb MCP OAuth\n  type: oauth2\n  surface: https://ai-api.weweb.io/v1/mcp\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_url: https://api.weweb.io/v2/oauth/authorize\n  token_url: https://api.weweb.io/v2/oauth/token\n  registration_url: https://api.weweb.io/v2/oauth/register\n  revocation_url: https://api.weweb.io/v2/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - mcp:write\n  bearer_methods:\n  - header\n  evidence: 'Docs: on first use the client opens a browser window to sign in to WeWeb and\
  \ authorize access; RFC 9728 metadata\n    at /.well-known/oauth-protected-resource/v1/mcp names https://api.weweb.io as authorization server.'\n- name: Project API key (customer apps)\n  type: apiKey\n  in: header\n  header: X-API-Key\n  surface: endpoints and table views of a customer-built WeWeb backend (per project)\n  evidence: 'Docs: when your project has Project key endpoints or views, the exported OpenAPI file declares the X-API-Key\n    header they need. This authenticates APIs that WeWeb customers build, not a WeWeb platform API.'\n"
source_yaml_url: https://artifacts.apis.io/wewebio/authentication/wewebio-authentication.yml
summary_line: 2 schemes
tags:
- Company
- No-Code
- Low-Code
- Application Builder
- Internal Tools
- MCP
- AI Agents
- Backend-as-a-Service
---
