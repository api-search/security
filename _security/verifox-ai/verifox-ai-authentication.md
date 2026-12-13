---
anonymous_access: false
api_key_in: []
api_specs:
- filename: verifox-ai-openapi-generated.yml
  format: yaml
  label: Verifox AI API
  slug: verifox-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifox-ai/openapi/_ae-authored/verifox-ai-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Verifox AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Verifox AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Verifox AI
provider_slug: verifox-ai
scheme_count: 1
schemes:
- evidence: Base URL api.verifox.ai/v1 · Auth X-API-Key header
  header: X-API-Key
  how_to_obtain: Create an API key via POST /v1/api-keys; the full key is returned once and must be stored securely.
  location: header
  name: X-API-Key
  type: apiKey
slug: verifox-ai-authentication
source_filename: verifox-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://verifox.ai/api-docs/api-keys
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://verifox.ai/api-docs/api-keys\nsources:\n- https://verifox.ai/api-docs/api-keys\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: Base URL api.verifox.ai/v1 · Auth X-API-Key header\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create an API key via POST /v1/api-keys; the full key is returned once and must be stored securely.\nnote: No OAuth2 or other authentication schemes are documented on the page.\ndocs: https://verifox.ai/api-docs/api-keys\n"
source_yaml_url: https://artifacts.apis.io/verifox-ai/authentication/verifox-ai-authentication.yml
summary_line: 1 scheme
tags:
- Email Verification
- B2B SaaS
- Privacy
- Marketing
---
