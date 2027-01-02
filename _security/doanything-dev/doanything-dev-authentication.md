---
anonymous_access: false
api_key_in: []
api_specs:
- filename: doanything-dev-openapi-generated.yml
  format: yaml
  label: DoAnything API
  slug: doanything-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doanything-dev/openapi/_ae-authored/doanything-dev-openapi-generated.yml
auth_types: []
description: Authentication schemes for DoAnything API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: DoAnything Authentication
name_suffix: Authentication
oauth_flows: []
overview: DoAnything declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: DoAnything
provider_slug: doanything-dev
scheme_count: 2
schemes:
- evidence: DoAnything supports Authorization Bearer and x-api-key authentication.
  header: Authorization
  how_to_obtain: Create an API key in the console (/console/keys) and use the displayed key.
  location: header
  name: Authorization Bearer
  type: http-bearer
- evidence: 'Method 2: x-api-key (Anthropic style) curl https://api.doanything.dev/v1/models \ -H "x-api-key: $DOANYTHING_API_KEY "'
  header: x-api-key
  how_to_obtain: Create an API key in the console (/console/keys) and use the displayed key.
  location: header
  name: x-api-key
  type: apiKey
slug: doanything-dev-authentication
source_filename: doanything-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://doanything.dev/docs/authentication
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://doanything.dev/docs/authentication\nsources:\n- https://doanything.dev/docs/authentication\n- https://doanything.dev/docs/quickstart\ndescription: Authentication schemes for DoAnything API\nschemes:\n- type: http-bearer\n  name: Authorization Bearer\n  evidence: DoAnything supports Authorization Bearer and x-api-key authentication.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the console (/console/keys) and use the displayed key.\n- type: apiKey\n  name: x-api-key\n  evidence: 'Method 2: x-api-key (Anthropic style) curl https://api.doanything.dev/v1/models \\ -H \"x-api-key: $DOANYTHING_API_KEY \"'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create an API key in the console (/console/keys) and use the displayed key.\ndocs: https://doanything.dev/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/doanything-dev/authentication/doanything-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- LLM
- Open-Weight
- Artificial Intelligence
- Streaming
---
