---
anonymous_access: false
api_key_in: []
api_specs:
- filename: periskop-ai-shopping-discovery-api-openapi.yml
  format: yaml
  label: Periskop Shopping Discovery API
  slug: periskop-ai-shopping-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/periskop-ai/openapi/periskop-ai-shopping-discovery-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Periskop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Periskop secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Periskop
provider_slug: periskop-ai
scheme_count: 1
schemes:
- bearerFormat: Periskop dp_ API key
  description: 'Send your Periskop API key (starts with `dp_`) as a Bearer token: `Authorization: Bearer dp_...`. Create keys in the Periskop developer portal at https://periskop.ai/developer/keys.'
  name: bearerApiKey
  scheme: bearer
  sources:
  - openapi/periskop-ai-openapi.yaml
  type: http
slug: periskop-ai-authentication
source_filename: periskop-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/periskop-ai-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: Periskop dp_ API key\n  description: 'Send your Periskop API key (starts with `dp_`) as a Bearer token: `Authorization:\n    Bearer dp_...`. Create keys in the Periskop developer portal at https://periskop.ai/developer/keys.'\n  sources:\n  - openapi/periskop-ai-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/periskop-ai/authentication/periskop-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Product Discovery
- Shopping
- Agents
- Commerce
---
