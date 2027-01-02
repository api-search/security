---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Mnemosyne OS Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mnemosyne OS declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Mnemosyne OS
provider_slug: mnemosyne-os-io
scheme_count: 3
schemes:
- bearerFormat: JWT
  description: One JWT per app, issued after the user grants the manifest rights in a real system window; an allowlist of origins; remote web pages are refused.
  evidence: https://mnemosyne-os.io/dev
  name: app-jwt
  scheme: bearer
  type: http
- description: A cartridge can only get the permissions it declared (e.g. vault:write).
  evidence: https://mnemosyne-os.io/dev
  name: cartridge-permissions
  type: manifest
- description: stdio MCP server on the local machine; the agent sees the vaults listed in the config, and no others.
  evidence: https://mnemosyne-os.io/mcp
  name: mcp-local
  type: none
slug: mnemosyne-os-io-authentication
source_filename: mnemosyne-os-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mnemosyne-os.io/dev\ndocs: https://mnemosyne-os.io/dev\nsummary: 'Local-only surface: no account or cloud credential. A Layer 2 app registers a manifest over WebSocket\n  on 127.0.0.1:7799, the user grants or refuses the rights in a system window, and the app receives one JWT; origins\n  are allowlisted. Cartridges receive only the permissions they declared. The MCP server runs as a local stdio process\n  scoped by MNEMO_VAULTS.'\nschemes:\n- name: app-jwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: One JWT per app, issued after the user grants the manifest rights in a real system window; an allowlist\n    of origins; remote web pages are refused.\n  evidence: https://mnemosyne-os.io/dev\n- name: cartridge-permissions\n  type: manifest\n  description: A cartridge can only get the permissions it declared (e.g. vault:write).\n  evidence: https://mnemosyne-os.io/dev\n- name: mcp-local\n  type:\
  \ none\n  description: stdio MCP server on the local machine; the agent sees the vaults listed in the config, and no others.\n  evidence: https://mnemosyne-os.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/mnemosyne-os-io/authentication/mnemosyne-os-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Memory
- Local-First
- AI Agents
- MCP
- Knowledge Management
- Desktop Software
- SDK
- Personal Knowledge Base
---
