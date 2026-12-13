---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wandura-ai-jobs-api-openapi.yml
  format: yaml
  label: Wandura AI Jobs API
  slug: wandura-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wandura-ai/openapi/wandura-ai-jobs-api-openapi.yml
- filename: wandura-ai-models-api-openapi.yml
  format: yaml
  label: Wandura AI Models API
  slug: wandura-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wandura-ai/openapi/wandura-ai-models-api-openapi.yml
- filename: wandura-ai-styles-api-openapi.yml
  format: yaml
  label: Wandura AI Styles API
  slug: wandura-ai-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wandura-ai/openapi/wandura-ai-styles-api-openapi.yml
auth_types: []
description: Authentication is performed by sending an HTTP Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wandura AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wandura AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Wandura AI
provider_slug: wandura-ai
scheme_count: 1
schemes:
- evidence: 'TL;DR — Send `Authorization: Bearer <API key>` on every request, from your servers only.'
  header: Authorization
  how_to_obtain: Admins and Developers create, rotate and revoke keys on the Developers page of partner.wandura.ai.
  location: header
  name: Bearer token
  type: http-bearer
slug: wandura-ai-authentication
source_filename: wandura-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.wandura.ai/developers/authentication.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.wandura.ai/developers/authentication.md\nsources:\n- https://docs.wandura.ai/developers/authentication.md\n- https://docs.wandura.ai/developers/authentication\n- https://docs.wandura.ai/v1/developers/authentication\n- https://docs.wandura.ai/vi/developers/authentication\ndescription: Authentication is performed by sending an HTTP Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'TL;DR — Send `Authorization: Bearer <API key>` on every request, from your servers only.'\n  location: header\n  header: Authorization\n  how_to_obtain: Admins and Developers create, rotate and revoke keys on the Developers page of partner.wandura.ai.\ndocs: https://docs.wandura.ai/developers/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/wandura-ai/authentication/wandura-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Creative
- Media
- Studio
- Generative
---
