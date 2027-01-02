---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tokenless-anthropic-api-openapi.yml
  format: yaml
  label: Tokenless Anthropic API
  slug: tokenless-anthropic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenless/openapi/tokenless-anthropic-api-openapi.yml
- filename: tokenless-byok-api-openapi.yml
  format: yaml
  label: Tokenless BYOK API
  slug: tokenless-byok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenless/openapi/tokenless-byok-api-openapi.yml
- filename: tokenless-openai-api-openapi.yml
  format: yaml
  label: Tokenless Open AI API
  slug: tokenless-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenless/openapi/tokenless-openai-api-openapi.yml
- filename: tokenless-usage-api-openapi.yml
  format: yaml
  label: Tokenless Usage API
  slug: tokenless-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenless/openapi/tokenless-usage-api-openapi.yml
auth_types: []
description: Authentication methods for Tokenless API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tokenless Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tokenless declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tokenless
provider_slug: tokenless
scheme_count: 1
schemes:
- evidence: 'curl https://api.usetokenless.com/openai/v1/chat/completions \  -H "Authorization: Bearer $TOKENLESS_API_KEY" \  -H "Content-Type: application/json" \  -d ''{...}'''
  header: Authorization
  how_to_obtain: Create an API key in the Tokenless dashboard (https://dashboard.usetokenless.com/access) and export it as TOKENLESS_API_KEY.
  location: header
  name: Authorization
  type: apiKey
slug: tokenless-authentication
source_filename: tokenless-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.usetokenless.com/quickstart.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.usetokenless.com/quickstart.md\nsources:\n- https://docs.usetokenless.com/quickstart.md\ndescription: Authentication methods for Tokenless API\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'curl https://api.usetokenless.com/openai/v1/chat/completions \\  -H \"Authorization: Bearer $TOKENLESS_API_KEY\" \\  -H \"Content-Type:\n    application/json\" \\  -d ''{...}'''\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Tokenless dashboard (https://dashboard.usetokenless.com/access) and export it as TOKENLESS_API_KEY.\ndocs: https://docs.usetokenless.com/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/tokenless/authentication/tokenless-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- LLM Routing
- OpenAI-Compatible
- Anthropic Compatible
- Reinforcement Learning
- Evaluation
- Developer Tools
---
