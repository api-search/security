---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for Meta (Llama) APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Llama Authentication
name_suffix: Authentication
oauth_flows: []
overview: Llama declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Llama
provider_slug: llama
scheme_count: 1
schemes:
- evidence: 'Pass the key as a Bearer token in the `Authorization` header:'
  header: Authorization
  how_to_obtain: Create and manage keys in the Model API dashboard, then copy the key (shown only once).
  location: header
  name: Bearer
  type: http-bearer
slug: llama-authentication
source_filename: llama-authentication.yml
source_heading: Authentication Profile
source_url: https://dev.meta.ai/docs/authentication.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://dev.meta.ai/docs/authentication.md\nsources:\n- https://dev.meta.ai/docs/authentication.md\n- https://dev.meta.ai/docs/muse-code/auth.md\n- https://dev.meta.ai/docs/authentication\n- https://dev.meta.ai/docs/muse-code/auth\ndescription: Authentication schemes for Meta (Llama) APIs\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Pass the key as a Bearer token in the `Authorization` header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create and manage keys in the Model API dashboard, then copy the key (shown only once).\nnote: No OAuth2, apiKey, or other authentication methods are documented on the provided pages.\ndocs: https://dev.meta.ai/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/llama/authentication/llama-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- LLM
- Machine Learning
- Meta
- Open Source
- Natural Language Processing
- Foundation Models
---
