---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Zelos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zelos declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Zelos
provider_slug: zelos-cloud
scheme_count: 3
schemes:
- applies_to: Zelos Cloud (CLI and app sign-in)
  description: zelos login signs in to Zelos Cloud using the OAuth2 device authorization flow — it prints a link to open in any browser, then stores credentials in the system keyring (service io.zeloscloud.zelos-app), or in login-token.json in the data folder when no keyring is reachable or ZELOS_TOKEN_STORE=file.
  flow: device_code
  name: Zelos Cloud sign-in (OAuth 2.0 device authorization)
  type: oauth2
- applies_to: Registering a headless agent to an organization
  description: Organization owners create registration keys with zelos keys create (single use by default; --reusable, --ephemeral for CI, --expires-in-days 1-90). zelos agent register asks for the key with input hidden, or reads ZELOS_AGENT_KEY / standard input in a script. The key is shown once.
  key_prefix: zk_
  name: Agent registration key
  type: apiKey
- applies_to: Zelos MCP server (http://127.0.0.1:2300/mcp)
  description: The MCP server answers only programs on the agent's own computer ("loopback clients only") and is gated by plan (Team or Enterprise) and per-agent Read or Read/Write access settings; the docs describe no token for MCP clients.
  name: Loopback-only MCP access
  type: network
slug: zelos-cloud-authentication
source_filename: zelos-cloud-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Zelos authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.zeloscloud.io/latest/reference/cli/\n- https://docs.zeloscloud.io/latest/app/mcp/\ndocs: https://docs.zeloscloud.io/latest/reference/cli/\nschemes:\n- name: Zelos Cloud sign-in (OAuth 2.0 device authorization)\n  type: oauth2\n  flow: device_code\n  applies_to: Zelos Cloud (CLI and app sign-in)\n  description: zelos login signs in to Zelos Cloud using the OAuth2 device authorization flow — it prints a link to open in any browser, then stores credentials in the system keyring (service io.zeloscloud.zelos-app), or in login-token.json in the data folder when no keyring is reachable or ZELOS_TOKEN_STORE=file.\n- name: Agent registration key\n  type: apiKey\n  key_prefix: zk_\n  applies_to: Registering a headless agent to an organization\n  description: Organization owners create registration keys with zelos keys create (single use by default; --reusable, --ephemeral for CI, --expires-in-days\
  \ 1-90). zelos agent register asks for the key with input hidden, or reads ZELOS_AGENT_KEY / standard input in a script. The key is shown once.\n- name: Loopback-only MCP access\n  type: network\n  applies_to: Zelos MCP server (http://127.0.0.1:2300/mcp)\n  description: The MCP server answers only programs on the agent's own computer (\"loopback clients only\") and is gated by plan (Team or Enterprise) and per-agent Read or Read/Write access settings; the docs describe no token for MCP clients.\nnotes: The docs do not describe authentication on the agent's gRPC endpoint (default localhost:2300) used by the SDKs.\n"
source_yaml_url: https://artifacts.apis.io/zelos-cloud/authentication/zelos-cloud-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Hardware
- Telemetry
- Observability
- Testing
- IoT
- Data Platform
- MCP
- gRPC
---
