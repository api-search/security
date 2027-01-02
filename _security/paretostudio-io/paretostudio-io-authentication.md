---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ParetoStudio Authentication
name_suffix: Authentication
oauth_flows: []
overview: ParetoStudio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ParetoStudio
provider_slug: paretostudio-io
scheme_count: 1
schemes:
- env_var: PARETOSTUDIO_API_KEY
  evidence: API keys authenticate the Chrome Extension and the MCP server. Each key is tied to one account and inherits its plan's rate limits and write permissions.
  header: Authorization
  name: psk API key
  note: 'Bearer transport observed in the first-party paretostudio-mcp 0.4.1 package (Authorization: Bearer ${apiKey}).'
  prefix: psk_
  scheme: bearer
  type: http
  where: Settings → Developer → Create Key
slug: paretostudio-io-authentication
source_filename: paretostudio-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://paretostudio.io/docs/api-keys\ndocs: https://paretostudio.io/docs/api-keys\nsummary: API keys prefixed psk_ authenticate the Chrome Extension, the MCP server and REST calls; each key is tied to one account and inherits its plan rate limits and write permissions. Keys are shown once and stored hashed; revocation is immediate and the client receives 401 on its next request.\nschemes:\n- name: psk API key\n  type: http\n  scheme: bearer\n  prefix: psk_\n  header: Authorization\n  env_var: PARETOSTUDIO_API_KEY\n  where: Settings → Developer → Create Key\n  evidence: API keys authenticate the Chrome Extension and the MCP server. Each key is tied to one account and inherits its plan's rate limits and write permissions.\n  note: 'Bearer transport observed in the first-party paretostudio-mcp 0.4.1 package (Authorization: Bearer ${apiKey}).'\n"
source_yaml_url: https://artifacts.apis.io/paretostudio-io/authentication/paretostudio-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Prompt Engineering
- AI Agents
- Agent Skills
- MCP
- Developer Tools
---
