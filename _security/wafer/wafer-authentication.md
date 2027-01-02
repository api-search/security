---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wafer-openapi-generated.yml
  format: yaml
  label: Wafer Serverless API
  slug: wafer-serverless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wafer/openapi/_ae-authored/wafer-openapi-generated.yml
- filename: wafer-openapi-generated.yml
  format: yaml
  label: Wafer Account API
  slug: wafer-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wafer/openapi/_ae-authored/wafer-openapi-generated.yml
- filename: wafer-openapi-generated.yml
  format: yaml
  label: Wafer Pricing API
  slug: wafer-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wafer/openapi/_ae-authored/wafer-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Wafer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wafer declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Wafer
provider_slug: wafer
scheme_count: 2
schemes:
- applies_to:
  - pass.wafer.ai
  - api.wafer.ai
  format: 'Authorization: Bearer <YOUR_WAFER_API_KEY>'
  header: Authorization
  scheme: bearer
  type: http
- applies_to:
  - pass.wafer.ai
  in: header
  name: x-api-key
  note: Anthropic-style clients can send the key as x-api-key instead.
  type: apiKey
slug: wafer-authentication
source_filename: wafer-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Wafer authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.wafer.ai/serverless.md\ndocs: https://docs.wafer.ai/serverless\nschemes:\n- type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer <YOUR_WAFER_API_KEY>'\n  applies_to:\n  - pass.wafer.ai\n  - api.wafer.ai\n- type: apiKey\n  in: header\n  name: x-api-key\n  note: Anthropic-style clients can send the key as x-api-key instead.\n  applies_to:\n  - pass.wafer.ai\nkey_management: Customers add credits and create an API key in the Wafer app (app.wafer.ai). Replica changes need a key Wafer has enabled for replica management.\nenv_var: WAFER_API_KEY\nanonymous:\n- GET https://pass.wafer.ai/v1/models (list prices without a key)\n- GET https://www.wafer.ai/api/pricing\n- https://docs.wafer.ai/mcp\n"
source_yaml_url: https://artifacts.apis.io/wafer/authentication/wafer-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Inference
- LLM
- OpenAI-Compatible
- Anthropic Compatible
- Open Models
- GPU
- Serverless
---
