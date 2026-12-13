---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Viite Authentication
name_suffix: Authentication
oauth_flows: []
overview: Viite declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Viite
provider_slug: viite-ai
scheme_count: 1
schemes:
- evidence: 'Pass the key via getToken ; every request is sent as Authorization: Bearer <key>'
  header: Authorization
  how_to_obtain: Keys are minted from Business Studio dashboard (Settings → API keys) by org admins/owners.
  location: header
  name: VIITE_API_KEY
  type: http-bearer
slug: viite-ai-authentication
source_filename: viite-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.viite.ai/getting-started/api-keys/
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.viite.ai/getting-started/api-keys/\nsources:\n- https://developer.viite.ai/getting-started/api-keys/\n- https://developer.viite.ai/getting-started/introduction/\nschemes:\n- type: http-bearer\n  name: VIITE_API_KEY\n  evidence: 'Pass the key via getToken ; every request is sent as Authorization: Bearer <key>'\n  location: header\n  header: Authorization\n  how_to_obtain: Keys are minted from Business Studio dashboard (Settings → API keys) by org admins/owners.\ndocs: https://developer.viite.ai/getting-started/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/viite-ai/authentication/viite-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Automation
- Business
- Software-as-a-Service
- Productivity
---
