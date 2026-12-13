---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods described on the Quickstart page.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Nysa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nysa declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Nysa
provider_slug: usenysa-com
scheme_count: 2
schemes:
- evidence: OAuth Agents on your computer that can open a browser (Claude, Claude Code, Codex, Cursor) Add the server, then sign in with Google when asked.
  flows:
  - authorization_code
  name: OAuth
  type: oauth2
- evidence: 'API key Agents on a server or without a browser (Hermes, OpenClaw, scripts) Create a key under Settings → API keys , then send Authorization: Bearer nysa_... .'
  header: Authorization
  how_to_obtain: Create a key under Settings → API keys.
  location: header
  name: API key
  type: apiKey
slug: usenysa-com-authentication
source_filename: usenysa-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.usenysa.com/quickstart/
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.usenysa.com/quickstart/\nsources:\n- https://docs.usenysa.com/quickstart/\ndescription: Authentication methods described on the Quickstart page.\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: OAuth Agents on your computer that can open a browser (Claude, Claude Code, Codex, Cursor) Add the server, then sign in with Google\n    when asked.\n  flows:\n  - authorization_code\n- type: apiKey\n  name: API key\n  evidence: 'API key Agents on a server or without a browser (Hermes, OpenClaw, scripts) Create a key under Settings → API keys , then send Authorization:\n    Bearer nysa_... .'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key under Settings → API keys.\ndocs: https://docs.usenysa.com/quickstart/\n"
source_yaml_url: https://artifacts.apis.io/usenysa-com/authentication/usenysa-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Memory
- Collaboration
- Security
- Team
---
