---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for Sprintra
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sprintra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sprintra declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sprintra
provider_slug: sprintra-io
scheme_count: 1
schemes:
- evidence: 'Authenticate once: paste a token from app.sprintra.io/agents when Claude Code prompts, then bind the current directory to your project'
  header: Authorization
  how_to_obtain: Paste a token from app.sprintra.io/agents or set the SPRINTRA_TOKEN environment variable in manual MCP config
  location: header
  name: Sprintra Token
  type: http-bearer
slug: sprintra-io-authentication
source_filename: sprintra-io-authentication.yml
source_heading: Authentication Profile
source_url: https://sprintra.io/docs/getting-started
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sprintra.io/docs/getting-started\nsources:\n- https://sprintra.io/docs/getting-started\n- https://sprintra.io/docs/install#claude-code\n- https://sprintra.io/docs/install#cursor\n- https://sprintra.io/docs/install#codex\ndescription: Authentication schemes for Sprintra\nschemes:\n- type: http-bearer\n  name: Sprintra Token\n  evidence: 'Authenticate once: paste a token from app.sprintra.io/agents when Claude Code prompts, then bind the current directory to your project'\n  location: header\n  header: Authorization\n  how_to_obtain: Paste a token from app.sprintra.io/agents or set the SPRINTRA_TOKEN environment variable in manual MCP config\ndocs: https://sprintra.io/docs/getting-started\n"
source_yaml_url: https://artifacts.apis.io/sprintra-io/authentication/sprintra-io-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Memory
- Development
- Software-as-a-Service
- Open Source
---
