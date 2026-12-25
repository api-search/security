---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Publink Authentication
name_suffix: Authentication
oauth_flows: []
overview: Publink declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Publink
provider_slug: publink-io
scheme_count: 2
schemes:
- applies_to: https://mcp.publink.io/mcp
  description: 'Publink access key, sent as: Bearer <key>. Request access at https://publink.io/contact/'
  evidence: MCP Registry entry io.publink/adcp-sales-agent, remotes[0].headers[Authorization] (isRequired true, isSecret true)
  header: Authorization
  in: header
  name: PublinkAccessKey
  provisioning: Keys are issued by the Publink team after a request through https://publink.io/contact/ ("Tell us what your agent does and we set up access." - publink.io/agents/). No self-serve signup is documented.
  scheme: bearer
  type: http
- authorization_servers:
  - https://adf-adserver.us.auth0.com
  bearer_methods_supported:
  - header
  description: The MCP endpoint publishes RFC 9728 protected-resource metadata naming an Auth0 tenant as its authorization server; anonymous initialize/tools/list answer 401 invalid_token. The flow itself is not documented in Publink's pages, and the token endpoint was not called.
  method: probed
  name: Auth0ProtectedResource
  observed: true
  scopes_supported:
  - openid
  - profile
  - email
  source: https://mcp.publink.io/.well-known/oauth-protected-resource
  status: 200
  type: oauth2
slug: publink-io-authentication
source_filename: publink-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://registry.modelcontextprotocol.io/v0/servers?search=io.publink/adcp-sales-agent\ndocs: https://publink.io/agents/\nname: Publink authentication\nschemes:\n- name: PublinkAccessKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: https://mcp.publink.io/mcp\n  description: 'Publink access key, sent as: Bearer <key>. Request access at https://publink.io/contact/'\n  evidence: MCP Registry entry io.publink/adcp-sales-agent, remotes[0].headers[Authorization] (isRequired true, isSecret true)\n  provisioning: Keys are issued by the Publink team after a request through https://publink.io/contact/ (\"Tell us what your agent does and we set up access.\" - publink.io/agents/). No self-serve signup is documented.\n- name: Auth0ProtectedResource\n  type: oauth2\n  observed: true\n  method: probed\n  source: https://mcp.publink.io/.well-known/oauth-protected-resource\n  status: 200\n  authorization_servers:\n\
  \  - https://adf-adserver.us.auth0.com\n  bearer_methods_supported:\n  - header\n  scopes_supported:\n  - openid\n  - profile\n  - email\n  description: The MCP endpoint publishes RFC 9728 protected-resource metadata naming an Auth0 tenant as its authorization server; anonymous initialize/tools/list answer 401 invalid_token. The flow itself is not documented in Publink's pages, and the token endpoint was not called.\nnon_interactive: true\nnote: No OpenAPI is published, so there are no securitySchemes to derive; this profile is read from the MCP Registry entry, the /agents/ page and the protected-resource metadata document.\n"
source_yaml_url: https://artifacts.apis.io/publink-io/authentication/publink-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Advertising
- Ad Tech
- AI Agents
- AdCP
- MCP
- Media Buying
- Programmatic Advertising
- CTV
---
