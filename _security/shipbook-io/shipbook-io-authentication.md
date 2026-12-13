---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Shipbook MCP and API access
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Shipbook Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shipbook declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Shipbook
provider_slug: shipbook-io
scheme_count: 2
schemes:
- evidence: 'Use this token in the Authorization header when configuring MCP servers in your AI assistant: Authorization: Bearer YOUR_MCP_TOKEN'
  header: Authorization
  how_to_obtain: Create an API key in the Authentication Keys section of the Shipbook console; the token is shown once when added.
  location: header
  name: API Key
  type: http-bearer
- evidence: Shipbook implements OAuth 2.1 for secure, token‑free authentication.
  how_to_obtain: Use dynamic client registration (handled by the MCP client) or use the public client ID a1db8df5‑ceb5‑4013‑8c35‑af9e457c69b5 for static client registration; the client redirects to Shipbook for login and authorization.
  name: OAuth 2.1
  type: oauth2
slug: shipbook-io-authentication
source_filename: shipbook-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.shipbook.io/docs/account_preferences/authentication-keys
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.shipbook.io/docs/account_preferences/authentication-keys\nsources:\n- https://www.shipbook.io/docs/account_preferences/authentication-keys\n- https://www.shipbook.io/docs/mcp\n- https://www.shipbook.io/docs\n- https://www.shipbook.io/docs/qa/getting_started\ndescription: Authentication methods for Shipbook MCP and API access\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Use this token in the Authorization header when configuring MCP servers in your AI assistant: Authorization: Bearer YOUR_MCP_TOKEN'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Authentication Keys section of the Shipbook console; the token is shown once when added.\n- type: oauth2\n  name: OAuth 2.1\n  evidence: Shipbook implements OAuth 2.1 for secure, token‑free authentication.\n  how_to_obtain: Use dynamic client registration (handled by the\
  \ MCP client) or use the public client ID a1db8df5‑ceb5‑4013‑8c35‑af9e457c69b5\n    for static client registration; the client redirects to Shipbook for login and authorization.\ndocs: https://www.shipbook.io/docs/account_preferences/authentication-keys\n"
source_yaml_url: https://artifacts.apis.io/shipbook-io/authentication/shipbook-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Logging
- Mobile
- Artificial Intelligence
- Developer Tools
---
