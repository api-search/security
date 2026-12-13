---
anonymous_access: false
api_key_in: []
auth_types: []
description: Timix.AI authenticates API requests using a secret API key that is provided either as a custom header or as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Timix AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Timix AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Timix AI
provider_slug: timix-ai
scheme_count: 1
schemes:
- evidence: 'Send the key as `X-Api-Key: <key>`.'
  header: X-Api-Key
  how_to_obtain: The API key is returned once after a successful agent sign‑up (see Call 2 response).
  location: header
  name: X-Api-Key
  type: apiKey
slug: timix-ai-authentication
source_filename: timix-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://timix.ai/auth.md
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://timix.ai/auth.md\nsources:\n- https://timix.ai/auth.md\n- https://timix.ai/tutorials/first-time-setup\ndescription: Timix.AI authenticates API requests using a secret API key that is provided either as a custom header or as a Bearer token.\nschemes:\n- type: apiKey\n  name: X-Api-Key\n  evidence: 'Send the key as `X-Api-Key: <key>`.'\n  location: header\n  header: X-Api-Key\n  how_to_obtain: The API key is returned once after a successful agent sign‑up (see Call 2 response).\nnote: No OAuth2, http-basic, JWT, HMAC, mTLS, or other authentication methods are documented. 1 extracted row(s) were dropped because their quote\n  was not on the page.\ndocs: https://timix.ai/auth.md\n"
source_yaml_url: https://artifacts.apis.io/timix-ai/authentication/timix-ai-authentication.yml
summary_line: 1 scheme
tags:
- Time Tracking
- Billing
- Artificial Intelligence
- Professional Services
- Software-as-a-Service
---
