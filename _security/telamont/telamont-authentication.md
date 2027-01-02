---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Telamont Authentication
name_suffix: Authentication
oauth_flows: []
overview: Telamont declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Telamont
provider_slug: telamont
scheme_count: 1
schemes:
- authorization_server: https://clerk.telamont.com
  bearer: header
  evidence: '401 with WWW-Authenticate: Bearer resource_metadata=... on anonymous tools/list; protected-resource metadata names clerk.telamont.com (probed 2026-12-24)'
  metadata: https://clerk.telamont.com/.well-known/oauth-authorization-server
  name: oauth2
  scopes:
  - user:org:read
  surface: https://mcp.telamont.com/mcp
  type: oauth2
slug: telamont-authentication
source_filename: telamont-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mcp.telamont.com/.well-known/oauth-protected-resource/mcp\ndocs: https://www.telamont.com/integrations/claude\nsummary: The only public machine surface, the remote MCP server, is protected by OAuth\n  2.0 bearer tokens issued by clerk.telamont.com (Clerk). Users sign in with their\n  Telamont account and choose an organization; there is no public REST API or API-key\n  scheme.\nschemes:\n- name: oauth2\n  type: oauth2\n  surface: https://mcp.telamont.com/mcp\n  authorization_server: https://clerk.telamont.com\n  metadata: https://clerk.telamont.com/.well-known/oauth-authorization-server\n  bearer: header\n  scopes:\n  - user:org:read\n  evidence: '401 with WWW-Authenticate: Bearer resource_metadata=... on anonymous\n    tools/list; protected-resource metadata names clerk.telamont.com (probed 2026-12-24)'\n"
source_yaml_url: https://artifacts.apis.io/telamont/authentication/telamont-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Construction
- Construction Technology
- Contract Management
- Risk Management
- Artificial Intelligence
- MCP
- Document Analysis
---
