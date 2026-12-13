---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trymorse-ai-audio-api-openapi.yml
  format: yaml
  label: Morse Audio API
  slug: trymorse-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-audio-api-openapi.yml
- filename: trymorse-ai-fetch-api-openapi.yml
  format: yaml
  label: Morse Fetch API
  slug: trymorse-ai-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-fetch-api-openapi.yml
- filename: trymorse-ai-images-api-openapi.yml
  format: yaml
  label: Morse Images API
  slug: trymorse-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-images-api-openapi.yml
- filename: trymorse-ai-messages-api-openapi.yml
  format: yaml
  label: Morse Messages API
  slug: trymorse-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-messages-api-openapi.yml
- filename: trymorse-ai-models-api-openapi.yml
  format: yaml
  label: Morse Models API
  slug: trymorse-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-models-api-openapi.yml
- filename: trymorse-ai-responses-api-openapi.yml
  format: yaml
  label: Morse Responses API
  slug: trymorse-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-responses-api-openapi.yml
- filename: trymorse-ai-search-api-openapi.yml
  format: yaml
  label: Morse Search API
  slug: trymorse-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-search-api-openapi.yml
- filename: trymorse-ai-version-api-openapi.yml
  format: yaml
  label: Morse Version API
  slug: trymorse-ai-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-version-api-openapi.yml
- filename: trymorse-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Morse Chat Completions API
  slug: trymorse-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-chat-completions-api-openapi.yml
auth_types: []
description: Morse uses a simple API‑key authentication scheme.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Morse Authentication
name_suffix: Authentication
oauth_flows: []
overview: Morse declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Morse
provider_slug: trymorse-ai
scheme_count: 1
schemes:
- evidence: 'Send your key as a Bearer token, keep it on a server, and limit what each key can do. Send your key in the Authorization header of every request: HTTP Authorization : Bearer sk_morse_...'
  header: Authorization
  how_to_obtain: Make and revoke keys on the console's API keys page.
  location: header
  name: Bearer
  type: http-bearer
slug: trymorse-ai-authentication
source_filename: trymorse-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://trymorse.ai/inference/docs/authentication
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://trymorse.ai/inference/docs/authentication\nsources:\n- https://trymorse.ai/inference/docs/authentication\n- https://trymorse.ai/inference/docs/sealed-api-keys\n- https://trymorse.ai/inference/docs/api\n- https://trymorse.ai/inference/docs/streaming\ndescription: Morse uses a simple API‑key authentication scheme.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send your key as a Bearer token, keep it on a server, and limit what each key can do. Send your key in the Authorization header of\n    every request: HTTP Authorization : Bearer sk_morse_...'\n  location: header\n  header: Authorization\n  how_to_obtain: Make and revoke keys on the console's API keys page.\ndocs: https://trymorse.ai/inference/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/trymorse-ai/authentication/trymorse-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Private Inference
- Security
- OpenAI-Compatible
---
