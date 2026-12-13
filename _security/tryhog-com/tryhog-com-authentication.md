---
anonymous_access: false
api_key_in: []
auth_types: []
description: Hog uses an API key that is sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hog Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hog declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hog
provider_slug: tryhog-com
scheme_count: 1
schemes:
- evidence: 'Use https://api.tryhog.com/mcp with the header Authorization: Bearer <YOUR_KEY> .'
  header: Authorization
  how_to_obtain: Create an API key in Settings › API keys & agents and copy it.
  location: header
  name: Bearer
  type: http-bearer
slug: tryhog-com-authentication
source_filename: tryhog-com-authentication.yml
source_heading: Authentication Profile
source_url: https://tryhog.com/agents
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tryhog.com/agents\nsources:\n- https://tryhog.com/agents\ndescription: Hog uses an API key that is sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Use https://api.tryhog.com/mcp with the header Authorization: Bearer <YOUR_KEY> .'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings › API keys & agents and copy it.\ndocs: https://tryhog.com/agents\n"
source_yaml_url: https://artifacts.apis.io/tryhog-com/authentication/tryhog-com-authentication.yml
summary_line: 1 scheme
tags:
- Sales
- Artificial Intelligence
- Automation
- Prospecting
- Calendar
---
