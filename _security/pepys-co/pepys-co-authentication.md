---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pepys-co-openapi-generated.yml
  format: yaml
  label: Pepys API
  slug: pepys-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepys-co/openapi/_ae-authored/pepys-co-openapi-generated.yml
auth_types: []
description: Authentication methods for Pepys API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pepys Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pepys declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pepys
provider_slug: pepys-co
scheme_count: 2
schemes:
- evidence: 'Create an API key in Settings → API keys and send it as a bearer token: Authorization: Bearer pk_live_… .'
  header: Authorization
  how_to_obtain: Create an API key in Settings → API keys; the full key is shown once at creation and starts with pk_live_.
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'If the caller is an MCP client rather than your own code, you do not need a key at all: the hosted MCP connector authenticates with OAuth.'
  name: OAuth
  type: oauth2
slug: pepys-co-authentication
source_filename: pepys-co-authentication.yml
source_heading: Authentication Profile
source_url: https://pepys.co/docs/api/authentication
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pepys.co/docs/api/authentication\nsources:\n- https://pepys.co/docs/api/authentication\n- https://pepys.co/docs/getting-started/create-an-account\n- https://pepys.co/docs/getting-started/your-first-transcription\n- https://pepys.co/docs/getting-started/credits-and-free-minutes\ndescription: Authentication methods for Pepys API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Create an API key in Settings → API keys and send it as a bearer token: Authorization: Bearer pk_live_… .'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → API keys; the full key is shown once at creation and starts with pk_live_.\n- type: oauth2\n  name: OAuth\n  evidence: 'If the caller is an MCP client rather than your own code, you do not need a key at all: the hosted MCP connector authenticates with\n    OAuth.'\ndocs: https://pepys.co/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/pepys-co/authentication/pepys-co-authentication.yml
summary_line: 2 schemes
tags:
- Transcription
- Artificial Intelligence
- Audio
- Video
- Software-as-a-Service
---
