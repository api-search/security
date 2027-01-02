---
anonymous_access: false
api_key_in: []
api_specs:
- filename: inflowave-io-openapi-generated.yml
  format: yaml
  label: Inflowave REST API
  slug: inflowave-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflowave-io/openapi/_ae-authored/inflowave-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Inflowave Authentication
name_suffix: Authentication
oauth_flows: []
overview: Inflowave declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Inflowave
provider_slug: inflowave-io
scheme_count: 4
schemes:
- applies_to:
  - https://api.inflowave.io
  - https://mcp.inflowave.io/mcp
  header: 'Authorization: Bearer ifw_your_key'
  key_prefix: ifw_
  name: Agency API key (Bearer)
  note: Keys are agency-scoped and carry the scopes granted at creation. Recommended shape.
  obtain: https://app.inflowave.io/master/profile?tab=api (agency owner; shown once at creation)
  scheme: bearer
  type: http
- applies_to:
  - https://api.inflowave.io
  in: header
  key_prefix: ifw_
  name: X-API-Key
  note: Same key as the Bearer shape.
  type: apiKey
- applies_to:
  - https://mcp.inflowave.io/claude/mcp
  - https://mcp.inflowave.io/mcp
  authorization_server_metadata: https://mcp.inflowave.io/.well-known/oauth-authorization-server
  dynamic_client_registration: true
  name: MCP connector OAuth
  note: Served metadata advertises authorization, token and registration endpoints on mcp.inflowave.io.
  protected_resource_metadata: https://mcp.inflowave.io/.well-known/oauth-protected-resource/mcp
  scopes:
  - mcp
  - offline_access
  type: oauth2
- applies_to:
  - https://api.inflowave.io/api/agent-runner
  env_vars:
  - INFLOWAVE_TOKEN
  - INFLOWAVE_API
  key_prefix: iwa_
  name: Code-agent API token
  obtain: 'In the app: Developer, then API tokens (beta)'
  scheme: bearer
  source: https://agents.inflowave.io/developers/agents/cli
  type: http
slug: inflowave-io-authentication
source_filename: inflowave-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://help.inflowave.io/mcp-documentation\ndocs: https://help.inflowave.io/mcp-documentation\nschemes:\n- type: http\n  scheme: bearer\n  name: Agency API key (Bearer)\n  applies_to:\n  - https://api.inflowave.io\n  - https://mcp.inflowave.io/mcp\n  key_prefix: ifw_\n  header: 'Authorization: Bearer ifw_your_key'\n  obtain: https://app.inflowave.io/master/profile?tab=api (agency owner; shown once at creation)\n  note: Keys are agency-scoped and carry the scopes granted at creation. Recommended shape.\n- type: apiKey\n  in: header\n  name: X-API-Key\n  applies_to:\n  - https://api.inflowave.io\n  key_prefix: ifw_\n  note: Same key as the Bearer shape.\n- type: oauth2\n  name: MCP connector OAuth\n  applies_to:\n  - https://mcp.inflowave.io/claude/mcp\n  - https://mcp.inflowave.io/mcp\n  authorization_server_metadata: https://mcp.inflowave.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://mcp.inflowave.io/.well-known/oauth-protected-resource/mcp\n\
  \  scopes:\n  - mcp\n  - offline_access\n  dynamic_client_registration: true\n  note: Served metadata advertises authorization, token and registration endpoints on mcp.inflowave.io.\n- type: http\n  scheme: bearer\n  name: Code-agent API token\n  applies_to:\n  - https://api.inflowave.io/api/agent-runner\n  key_prefix: iwa_\n  obtain: 'In the app: Developer, then API tokens (beta)'\n  source: https://agents.inflowave.io/developers/agents/cli\n  env_vars:\n  - INFLOWAVE_TOKEN\n  - INFLOWAVE_API\nerrors:\n  '401': A 401 means the key was not sent in one of the accepted shapes.\n"
source_yaml_url: https://artifacts.apis.io/inflowave-io/authentication/inflowave-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- CRM
- Marketing Agencies
- Marketing Automation
- Social Media
- Instagram
- Messaging
- Advertising
- White Label
- MCP
- AI Agents
---
