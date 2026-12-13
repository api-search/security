---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for PinAppAI MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PinAppAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: PinAppAI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PinAppAI
provider_slug: pinappai-com
scheme_count: 2
schemes:
- evidence: 'API key. For clients that authenticate with a static header, pass a bearer key: Authorization: Bearer ppk_... . Mint one from app.pinappai.com/api-keys'
  header: Authorization
  how_to_obtain: Mint one from app.pinappai.com/api-keys
  location: header
  name: API key
  type: http-bearer
- evidence: Browser sign-in, no key to paste. If your client supports MCP browser sign-in (Claude Code does), add the endpoint with no credentials.
  how_to_obtain: Browser sign‑in flow opens a browser to approve access
  name: Browser sign-in
  type: other
slug: pinappai-com-authentication
source_filename: pinappai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://pinappai.com/docs/getting-started/
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pinappai.com/docs/getting-started/\nsources:\n- https://pinappai.com/docs/getting-started/\n- https://pinappai.com/docs/getting-started/\n- https://pinappai.com/tr/docs/getting-started/\n- https://pinappai.com/docs/mcp/\ndescription: Authentication methods for PinAppAI MCP\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'API key. For clients that authenticate with a static header, pass a bearer key: Authorization: Bearer ppk_... . Mint one from app.pinappai.com/api-keys'\n  location: header\n  header: Authorization\n  how_to_obtain: Mint one from app.pinappai.com/api-keys\n- type: other\n  name: Browser sign-in\n  evidence: Browser sign-in, no key to paste. If your client supports MCP browser sign-in (Claude Code does), add the endpoint with no credentials.\n  how_to_obtain: Browser sign‑in flow opens a browser to approve access\ndocs: https://pinappai.com/docs/getting-started/\n"
source_yaml_url: https://artifacts.apis.io/pinappai-com/authentication/pinappai-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Visual-Change-Requests
- Web Development
- Collaboration
- Istanbul
---
