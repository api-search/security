---
anonymous_access: false
api_key_in: []
api_specs:
- filename: modularai-openapi-generated.yml
  format: yaml
  label: Modular API
  slug: modularai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modularai/openapi/_ae-authored/modularai-openapi-generated.yml
auth_types: []
description: API keys authenticate requests to model endpoints.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Modular Authentication
name_suffix: Authentication
oauth_flows: []
overview: Modular declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Modular
provider_slug: modularai
scheme_count: 1
schemes:
- evidence: API keys authenticate requests to model endpoints.
  header: Authorization
  how_to_obtain: Create an API key in the console and export it as MODULAR_API_KEY.
  location: header
  name: Modular API Key
  type: http-bearer
slug: modularai-authentication
source_filename: modularai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.modular.com/administration/api-keys.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.modular.com/administration/api-keys.md\nsources:\n- https://docs.modular.com/administration/api-keys.md\n- https://docs.modular.com/quickstart.md\ndescription: API keys authenticate requests to model endpoints.\nschemes:\n- type: http-bearer\n  name: Modular API Key\n  evidence: API keys authenticate requests to model endpoints.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the console and export it as MODULAR_API_KEY.\ndocs: https://docs.modular.com/administration/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/modularai/authentication/modularai-authentication.yml
summary_line: 1 scheme
tags:
- Inference
- AI Infrastructure
- GPU
- Cloud
- Model Serving
- Heterogeneous Compute
- LLM
- AI Agents
---
