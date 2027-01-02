---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aniwaffle-com-openapi-generated.yml
  format: yaml
  label: Aniwaffle API
  slug: aniwaffle-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aniwaffle-com/openapi/_ae-authored/aniwaffle-com-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Aniwaffle Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aniwaffle declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Aniwaffle
provider_slug: aniwaffle-com
scheme_count: 1
schemes:
- evidence: 'Every request sends a workspace API key as a bearer token:'
  header: Authorization
  how_to_obtain: Create a key in Studio (API keys page) or via the CLI (`aniwaffle keys create`).
  location: header
  name: API key
  type: http-bearer
slug: aniwaffle-com-authentication
source_filename: aniwaffle-com-authentication.yml
source_heading: Authentication Profile
source_url: https://aniwaffle.com/docs/authentication.md
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://aniwaffle.com/docs/authentication.md\nsources:\n- https://aniwaffle.com/docs/authentication.md\n- https://aniwaffle.com/docs/authentication\n- https://aniwaffle.com/docs/cli\n- https://aniwaffle.com/docs/ja/authentication\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'Every request sends a workspace API key as a bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Studio (API keys page) or via the CLI (`aniwaffle keys create`).\ndocs: https://aniwaffle.com/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/aniwaffle-com/authentication/aniwaffle-com-authentication.yml
summary_line: 1 scheme
tags:
- Text-to-Speech
- Voice Cloning
- AI Companion
- VTuber
- Real-Time Streaming
- Japanese
- Adult Content
---
