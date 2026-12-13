---
anonymous_access: false
api_key_in: []
api_specs:
- filename: patchrooms-com-openapi-generated.yml
  format: yaml
  label: Patchrooms API
  slug: patchrooms-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchrooms-com/openapi/_ae-authored/patchrooms-com-openapi-generated.yml
auth_types: []
description: Authentication methods for Patchrooms API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Patchrooms Authentication
name_suffix: Authentication
oauth_flows: []
overview: Patchrooms declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Patchrooms
provider_slug: patchrooms-com
scheme_count: 1
schemes:
- evidence: The response `key` is the plaintext operational secret — shown once. Write it to `.env` as `PATCHROOMS_API_KEY=...`
  header: Authorization
  how_to_obtain: Mint an operational key via the API endpoint `/projects/<PID>/keys` using the setup token; the returned key is stored as `PATCHROOMS_API_KEY`.
  location: header
  name: Operational API Key
  type: apiKey
slug: patchrooms-com-authentication
source_filename: patchrooms-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.patchrooms.com/for-agents/setup/
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.patchrooms.com/for-agents/setup/\nsources:\n- https://docs.patchrooms.com/for-agents/setup/\n- https://docs.patchrooms.com/start/quickstart/\ndescription: Authentication methods for Patchrooms API\nschemes:\n- type: apiKey\n  name: Operational API Key\n  evidence: The response `key` is the plaintext operational secret — shown once. Write it to `.env` as `PATCHROOMS_API_KEY=...`\n  location: header\n  header: Authorization\n  how_to_obtain: Mint an operational key via the API endpoint `/projects/<PID>/keys` using the setup token; the returned key is stored as `PATCHROOMS_API_KEY`.\nnote: No OAuth2 flows are documented. 1 extracted row(s) were dropped because their quote was not on the page.\ndocs: https://docs.patchrooms.com/for-agents/setup/\n"
source_yaml_url: https://artifacts.apis.io/patchrooms-com/authentication/patchrooms-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Collaboration
- Code Review
- Feedback
- Development
---
