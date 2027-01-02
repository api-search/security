---
anonymous_access: false
api_key_in: []
api_specs:
- filename: atmeeai-openapi-generated.yml
  format: yaml
  label: Atmee.ai API
  slug: atmeeai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atmeeai/openapi/_ae-authored/atmeeai-openapi-generated.yml
auth_types: []
description: Authentication methods for Atmee API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Atmee.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Atmee.ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Atmee.ai
provider_slug: atmeeai
scheme_count: 1
schemes:
- evidence: Send the key in the X-Api-Key header, from your server only.
  header: X-Api-Key
  how_to_obtain: Create a key in Studio → API → Create API Key, or via the atmee CLI (atmee keys create).
  location: header
  name: API Key
  type: apiKey
slug: atmeeai-authentication
source_filename: atmeeai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.atmee.ai/docs/api/api-keys
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.atmee.ai/docs/api/api-keys\nsources:\n- https://www.atmee.ai/docs/api/api-keys\n- https://www.atmee.ai/docs/api/quickstart\n- https://www.atmee.ai/docs/getting-started/introduction\n- https://www.atmee.ai/docs/getting-started/models\ndescription: Authentication methods for Atmee API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Send the key in the X-Api-Key header, from your server only.\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Create a key in Studio → API → Create API Key, or via the atmee CLI (atmee keys create).\ndocs: https://www.atmee.ai/docs/api/api-keys\n"
source_yaml_url: https://artifacts.apis.io/atmeeai/authentication/atmeeai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Avatars
- Conversational AI
- Voice
- Video
- Personas
- Digital Twin
- Consumer
---
