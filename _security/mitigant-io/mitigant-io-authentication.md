---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Mitigant Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mitigant declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Mitigant
provider_slug: mitigant-io
scheme_count: 1
schemes:
- description: Mitigant API key generated in the Mitigant web app (Settings, Application Keys / Connect Your Agent walkthrough). Scoped to the key's organization and role.
  in: header
  name: apiToken
  surface: https://mcp.mitigant.io/mcp
  type: apiKey
slug: mitigant-io-authentication
source_filename: mitigant-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Mitigant authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://mitigant.io/en/mcp; https://registry.modelcontextprotocol.io/v0/servers?search=mitigant\ndocs: https://mitigant.io/en/mcp\nschemes:\n- type: apiKey\n  in: header\n  name: apiToken\n  surface: https://mcp.mitigant.io/mcp\n  description: Mitigant API key generated in the Mitigant web app (Settings, Application Keys / Connect Your Agent\n    walkthrough). Scoped to the key's organization and role.\nsummary: A single API-key header (apiToken) on the remote MCP server. No OAuth metadata is served (/.well-known/oauth-protected-resource\n  and oauth-authorization-server on mcp.mitigant.io return 404).\n"
source_yaml_url: https://artifacts.apis.io/mitigant-io/authentication/mitigant-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cloud Security
- Adversary Emulation
- Security Testing
- MCP
- CSPM
- Kubernetes Security
- MITRE ATT&CK
---
