---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Flott Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flott declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Flott
provider_slug: flott-hq
scheme_count: 3
schemes:
- applies_to: https://api.flotthq.com/v1
  description: 'The public Flott API Portal states verbatim "To access the API, please use your API key in the request headers: api.flotthq.com/v1/". The header name is not stated publicly (the reference docs at docs.flotthq.com redirect to sign-in).'
  header_name: null
  in: header
  name: apiKey
  type: apiKey
- applies_to: https://mcp.flotthq.com/mcp
  description: Per FlottHQ/agent-plugins README, the first time the MCP server connects "you sign in to Flott and choose which workspaces it can reach"; connections can be seen and revoked at mcp.flotthq.com. The agent acts "as you, with exactly what your role allows".
  evidence: https://github.com/FlottHQ/agent-plugins/blob/main/README.md
  name: mcp-oauth
  type: oauth2
- applies_to: https://mcp.flotthq.com/mcp
  description: Without the plugin, the server can be added alone via mcp.flotthq.com/connect (a Flott workspace e-mail/password sign-in page). Anonymous tools/list returns 401.
  evidence: https://mcp.flotthq.com/connect
  name: mcp-bearer
  scheme: bearer
  type: http
slug: flott-hq-authentication
source_filename: flott-hq-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Flott authentication\ngenerated: '2026-12-16'\nmethod: searched\nsource: https://api.flotthq.com/\ndocs: https://api.flotthq.com/\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  applies_to: https://api.flotthq.com/v1\n  description: 'The public Flott API Portal states verbatim \"To access the API, please use your API key in the request\n    headers: api.flotthq.com/v1/\". The header name is not stated publicly (the reference docs at docs.flotthq.com redirect\n    to sign-in).'\n  header_name: null\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://mcp.flotthq.com/mcp\n  description: Per FlottHQ/agent-plugins README, the first time the MCP server connects \"you sign in to Flott and choose\n    which workspaces it can reach\"; connections can be seen and revoked at mcp.flotthq.com. The agent acts \"as you, with\n    exactly what your role allows\".\n  evidence: https://github.com/FlottHQ/agent-plugins/blob/main/README.md\n- name: mcp-bearer\n  type: http\n\
  \  scheme: bearer\n  applies_to: https://mcp.flotthq.com/mcp\n  description: Without the plugin, the server can be added alone via mcp.flotthq.com/connect (a Flott workspace e-mail/password\n    sign-in page). Anonymous tools/list returns 401.\n  evidence: https://mcp.flotthq.com/connect\n"
source_yaml_url: https://artifacts.apis.io/flott-hq/authentication/flott-hq-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Operations
- ERP
- Logistics
- Operational Control
- Business Applications
- Artificial Intelligence
- Y Combinator
---
