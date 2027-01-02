---
anonymous_access: false
api_key_in: []
auth_types:
- apiKey
- oauth2
- openIdConnect
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ActiveManage Authentication
name_suffix: Authentication
oauth_flows: []
overview: ActiveManage secures its APIs with apiKey, oauth2, and openIdConnect across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ActiveManage
provider_slug: activemanage-co-uk
scheme_count: 3
schemes:
- applies_to: Generated REST API (inbound)
  description: Inbound callers authenticate with an API key. A key belongs to an identity, and inherits that identity's permissions. Keys carry a name, enabled flag, expiry date, last-used timestamp and three capability flags (MCP, A2A, BI) that ship off.
  docs: https://www.activemanage.co.uk/docs/integrations/api/
  name: API key
  type: apiKey
- applies_to: MCP server (/mcp) and A2A server (/a2a)
  description: MCP credentials carry a capability on a ladder (None, Read, Write, Admin) mapped to OAuth scopes mcp:read, mcp:write and mcp:admin; issued tokens are listed and revocable under OAuth Tokens. The server supports the standard dynamic client registration flow. A2A shares MCP authentication.
  docs: https://www.activemanage.co.uk/docs/ai-and-agents/mcp-server/
  dynamic_client_registration: true
  name: OAuth 2.0 (MCP / A2A)
  scopes:
  - mcp:read
  - mcp:write
  - mcp:admin
  type: oauth2
- applies_to: Install acting as an identity provider for other applications
  description: An install can act as an OpenID Connect provider with clients, scopes, grant types, token lifetimes and revocation, and publishes a discovery document describing its endpoints.
  docs: https://www.activemanage.co.uk/docs/integrations/openid-connect-provider/
  name: OpenID Connect provider
  type: openIdConnect
slug: activemanage-co-uk-authentication
source_filename: activemanage-co-uk-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://www.activemanage.co.uk/docs/integrations/api/\ndocs: https://www.activemanage.co.uk/docs/integrations/api/\nnote: ActiveManage generates a REST API, MCP server and A2A server on each customer install; there is no single\n  shared API host. Authentication is configured per install.\nschemes:\n- name: API key\n  type: apiKey\n  applies_to: Generated REST API (inbound)\n  description: Inbound callers authenticate with an API key. A key belongs to an identity, and inherits that identity's\n    permissions. Keys carry a name, enabled flag, expiry date, last-used timestamp and three capability flags (MCP,\n    A2A, BI) that ship off.\n  docs: https://www.activemanage.co.uk/docs/integrations/api/\n- name: OAuth 2.0 (MCP / A2A)\n  type: oauth2\n  applies_to: MCP server (/mcp) and A2A server (/a2a)\n  description: MCP credentials carry a capability on a ladder (None, Read, Write, Admin) mapped to OAuth scopes\n    mcp:read,\
  \ mcp:write and mcp:admin; issued tokens are listed and revocable under OAuth Tokens. The server supports\n    the standard dynamic client registration flow. A2A shares MCP authentication.\n  scopes:\n  - mcp:read\n  - mcp:write\n  - mcp:admin\n  dynamic_client_registration: true\n  docs: https://www.activemanage.co.uk/docs/ai-and-agents/mcp-server/\n- name: OpenID Connect provider\n  type: openIdConnect\n  applies_to: Install acting as an identity provider for other applications\n  description: An install can act as an OpenID Connect provider with clients, scopes, grant types, token lifetimes\n    and revocation, and publishes a discovery document describing its endpoints.\n  docs: https://www.activemanage.co.uk/docs/integrations/openid-connect-provider/\n"
source_yaml_url: https://artifacts.apis.io/activemanage-co-uk/authentication/activemanage-co-uk-authentication.yml
summary_line: apiKey/oauth2/openIdConnect · 3 schemes
tags:
- Company
- Low-Code
- Business Applications
- Case Management
- ERP
- CRM
- MCP
- A2A
- United Kingdom
---
