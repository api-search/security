---
anonymous_access: false
api_key_in: []
api_specs:
- filename: neulume-ai-openapi-generated.yml
  format: yaml
  label: NeuLume API
  slug: neulume-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neulume-ai/openapi/_ae-authored/neulume-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: NeuLume Authentication
name_suffix: Authentication
oauth_flows: []
overview: NeuLume declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: NeuLume
provider_slug: neulume-ai
scheme_count: 1
schemes:
- evidence: 'Authentication All /api/v1/ endpoints use the header Authorization: Bearer <API_KEY>.'
  header: Authorization
  how_to_obtain: Keys are created on the API keys page of your account.
  location: header
  name: API key
  type: http-bearer
slug: neulume-ai-authentication
source_filename: neulume-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://ocr.neulume.ai/en/keys/
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ocr.neulume.ai/en/keys/\nsources:\n- https://ocr.neulume.ai/en/keys/\n- https://ocr.neulume.ai/en/docs/\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'Authentication All /api/v1/ endpoints use the header Authorization: Bearer <API_KEY>.'\n  location: header\n  header: Authorization\n  how_to_obtain: Keys are created on the API keys page of your account.\ndocs: https://ocr.neulume.ai/en/keys/\n"
source_yaml_url: https://artifacts.apis.io/neulume-ai/authentication/neulume-ai-authentication.yml
summary_line: 1 scheme
tags:
- OCR
---
