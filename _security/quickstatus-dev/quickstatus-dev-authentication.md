---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for QuickStatus.dev MCP server
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: QuickStatus.dev Authentication
name_suffix: Authentication
oauth_flows: []
overview: QuickStatus.dev declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: QuickStatus.dev
provider_slug: quickstatus-dev
scheme_count: 1
schemes:
- evidence: 'It authenticates with a workspace API key sent as `Authorization: Bearer`.'
  header: Authorization
  how_to_obtain: An owner or admin creates the key at https://quickstatus.dev/app/api-keys and exports it as the SP_API_KEY environment variable.
  location: header
  name: Workspace API key
  type: http-bearer
slug: quickstatus-dev-authentication
source_filename: quickstatus-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://quickstatus.dev/agent-setup/prompt.md
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://quickstatus.dev/agent-setup/prompt.md\nsources:\n- https://quickstatus.dev/agent-setup/prompt.md\ndescription: Authentication for QuickStatus.dev MCP server\nschemes:\n- type: http-bearer\n  name: Workspace API key\n  evidence: 'It authenticates with a workspace API key sent as `Authorization: Bearer`.'\n  location: header\n  header: Authorization\n  how_to_obtain: An owner or admin creates the key at https://quickstatus.dev/app/api-keys and exports it as the SP_API_KEY environment variable.\nnote: No OAuth flows are used.\ndocs: https://quickstatus.dev/agent-setup/prompt.md\n"
source_yaml_url: https://artifacts.apis.io/quickstatus-dev/authentication/quickstatus-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Uptime Monitoring
- Status Pages
- API Monitoring
- MCP Server
---
