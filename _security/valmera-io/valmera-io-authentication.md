---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Valmera Authentication
name_suffix: Authentication
oauth_flows: []
overview: Valmera declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Valmera
provider_slug: valmera-io
scheme_count: 2
schemes:
- evidence: Valmera is a remote Model Context Protocol server over streamable HTTP with OAuth 2.1, so in most clients the entire configuration is a URL and a sign-in.
  flows:
  - authorization_code
  how_to_obtain: The client reads the 401 challenge, discovers the authorization server, registers itself dynamically and opens a Valmera sign‑in and consent page.
  name: OAuth 2.1
  type: oauth2
- evidence: If it does not, paste a bearer token into the client's headers block instead.
  header: Authorization
  how_to_obtain: Generate a token (e.g., vlm_mcp_…) from Valmera and paste it into the client's headers.
  location: header
  name: Bearer token
  type: http-bearer
slug: valmera-io-authentication
source_filename: valmera-io-authentication.yml
source_heading: Authentication Profile
source_url: https://valmera.io/docs/getting-started
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://valmera.io/docs/getting-started\nsources:\n- https://valmera.io/docs/getting-started\n- https://valmera.io/mcp/setup\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: Valmera is a remote Model Context Protocol server over streamable HTTP with OAuth 2.1, so in most clients the entire configuration\n    is a URL and a sign-in.\n  flows:\n  - authorization_code\n  how_to_obtain: The client reads the 401 challenge, discovers the authorization server, registers itself dynamically and opens a Valmera sign‑in\n    and consent page.\n- type: http-bearer\n  name: Bearer token\n  evidence: If it does not, paste a bearer token into the client's headers block instead.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a token (e.g., vlm_mcp_…) from Valmera and paste it into the client's headers.\ndocs: https://valmera.io/docs/getting-started\n"
source_yaml_url: https://artifacts.apis.io/valmera-io/authentication/valmera-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Video Editing
- Automation
- Creators
- Marketing
---
