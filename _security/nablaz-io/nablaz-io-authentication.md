---
anonymous_access: true
api_key_in: []
api_specs:
- filename: nablaz-io-openapi-generated.yml
  format: yaml
  label: NablaZ Reader API
  slug: nablaz-reader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nablaz-io/openapi/_ae-authored/nablaz-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: NablaZ Authentication
name_suffix: Authentication
oauth_flows: []
overview: NablaZ declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: NablaZ
provider_slug: nablaz-io
scheme_count: 1
schemes:
- applies_to:
  - https://read.nablaz.io
  - https://read.nablaz.io/mcp
  note: 'MCP access: ''keyless, read-only; no write or signing path''.'
  type: none
slug: nablaz-io-authentication
source_filename: nablaz-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: NablaZ authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://nablaz.io/read.md\ndocs: https://nablaz.io/read.md\nsummary: \"The public reader API and MCP server are keyless and read-only: 'No key, no account: the read is over public logs, and it writes nothing.' Passkey sign-in exists only for the website (optional, to keep a list of opened records) per https://nablaz.io/legal.md.\"\nschemes:\n- type: none\n  applies_to: [https://read.nablaz.io, https://read.nablaz.io/mcp]\n  note: \"MCP access: 'keyless, read-only; no write or signing path'.\"\n"
source_yaml_url: https://artifacts.apis.io/nablaz-io/authentication/nablaz-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Agent Permissions
- Blockchain
- Audit Trail
- MCP
- Payments
- x402
- ERC-8004
---
