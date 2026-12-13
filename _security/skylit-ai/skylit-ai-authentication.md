---
anonymous_access: false
api_key_in: []
api_specs:
- filename: skylit-ai-account-api-openapi.yml
  format: yaml
  label: Skylit Account API
  slug: skylit-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-account-api-openapi.yml
- filename: skylit-ai-heatmap-api-openapi.yml
  format: yaml
  label: Skylit Heatmap API
  slug: skylit-ai-heatmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-heatmap-api-openapi.yml
- filename: skylit-ai-meta-api-openapi.yml
  format: yaml
  label: Skylit Meta API
  slug: skylit-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-meta-api-openapi.yml
- filename: skylit-ai-tempest-api-openapi.yml
  format: yaml
  label: Skylit Tempest API
  slug: skylit-ai-tempest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-tempest-api-openapi.yml
auth_types: []
description: Skylit API uses bearer authentication. Send your API key in the Authorization header on every request.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Skylit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skylit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Skylit
provider_slug: skylit-ai
scheme_count: 1
schemes:
- evidence: 'The Skylit Public API uses bearer authentication . Send your API key in the Authorization header on every request:'
  header: Authorization
  how_to_obtain: Generate and manage keys on the Developer page (API keys tab).
  location: header
  name: Bearer
  type: http-bearer
slug: skylit-ai-authentication
source_filename: skylit-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.skylit.ai/docs/api-reference/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.skylit.ai/docs/api-reference/authentication\nsources:\n- https://www.skylit.ai/docs/api-reference/authentication\n- https://www.skylit.ai/docs/patternpedia/pattern-rug-setup\n- https://www.skylit.ai/docs/nexus-trades/overview\n- https://www.skylit.ai/docs/api-reference/getting-started\ndescription: Skylit API uses bearer authentication. Send your API key in the Authorization header on every request.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'The Skylit Public API uses bearer authentication . Send your API key in the Authorization header on every request:'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate and manage keys on the Developer page (API keys tab).\nnote: No OAuth flows or other authentication schemes are documented on the provided pages.\ndocs: https://www.skylit.ai/docs/api-reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/skylit-ai/authentication/skylit-ai-authentication.yml
summary_line: 1 scheme
tags:
- Fintech
- Artificial Intelligence
- Trading
- Market Data
- Platform
---
