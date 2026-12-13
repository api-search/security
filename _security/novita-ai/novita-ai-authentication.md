---
anonymous_access: false
api_key_in: []
api_specs:
- filename: novita-ai-openai-api-openapi.yml
  format: yaml
  label: Novita AI Openai API
  slug: novita-ai-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novita-ai/openapi/novita-ai-openai-api-openapi.yml
auth_types: []
description: Novita AI API uses API keys sent as Bearer tokens in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Novita AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Novita AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Novita AI
provider_slug: novita-ai
scheme_count: 1
schemes:
- evidence: Authenticate Novita AI API requests by sending your API key as a Bearer token in the Authorization header; keys are managed on the settings page.
  header: Authorization
  how_to_obtain: API keys are created and managed on the Novita AI settings page (https://novita.ai/settings/key-management?utm_source=getstarted).
  location: header
  name: Bearer
  type: http-bearer
slug: novita-ai-authentication
source_filename: novita-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.novita.ai/api-reference/basic-authentication.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.novita.ai/api-reference/basic-authentication.md\nsources:\n- https://docs.novita.ai/api-reference/basic-authentication.md\n- https://docs.novita.ai/guides/sandbox-cli-auth.md\n- https://docs.novita.ai/guides/sandbox-faq-secrets.md\n- https://docs.novita.ai/guides/llm-api.md\ndescription: Novita AI API uses API keys sent as Bearer tokens in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Authenticate Novita AI API requests by sending your API key as a Bearer token in the Authorization header; keys are managed on the\n    settings page.\n  location: header\n  header: Authorization\n  how_to_obtain: API keys are created and managed on the Novita AI settings page (https://novita.ai/settings/key-management?utm_source=getstarted).\ndocs: https://docs.novita.ai/api-reference/basic-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/novita-ai/authentication/novita-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- LLM
- Inference
- GPU
- OpenAI-Compatible
- Image Generation
- Video Generation
- Audio
- Embeddings
- Sandbox
- MCP
- A2A
---
