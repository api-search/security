---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gnaniai-openapi-generated.yml
  format: yaml
  label: Gnaniai API
  slug: gnaniai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnaniai/openapi/_ae-authored/gnaniai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Gnaniai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gnaniai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Gnaniai
provider_slug: gnaniai
scheme_count: 1
schemes:
- evidence: Send the key in the `X-API-Key-ID` header on every request.
  header: X-API-Key-ID
  how_to_obtain: Generate an API key in the Gnani API dashboard.
  location: header
  name: X-API-Key-ID
  type: apiKey
slug: gnaniai-authentication
source_filename: gnaniai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.gnani.ai/api-keys-and-webhooks.md
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.gnani.ai/api-keys-and-webhooks.md\nsources:\n- https://docs.gnani.ai/api-keys-and-webhooks.md\n- https://docs.gnani.ai/api/introduction/quick-start.md\n- https://docs.gnani.ai/api/STT/quickstart.md\n- https://docs.gnani.ai/api/TTS/quickstart.md\nschemes:\n- type: apiKey\n  name: X-API-Key-ID\n  evidence: Send the key in the `X-API-Key-ID` header on every request.\n  location: header\n  header: X-API-Key-ID\n  how_to_obtain: Generate an API key in the Gnani API dashboard.\ndocs: https://docs.gnani.ai/api-keys-and-webhooks.md\n"
source_yaml_url: https://artifacts.apis.io/gnaniai/authentication/gnaniai-authentication.yml
summary_line: 1 scheme
tags:
- Conversational AI
- Voice AI
- Speech-to-Text
- Text-to-Speech
- Language-Model
- Enterprise AI
- Customer Service
- Sovereign AI
---
