---
anonymous_access: false
api_key_in: []
api_specs:
- filename: unraster-ai-account-api-openapi.yml
  format: yaml
  label: Unraster Account API
  slug: unraster-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unraster-ai/openapi/unraster-ai-account-api-openapi.yml
- filename: unraster-ai-batches-api-openapi.yml
  format: yaml
  label: Unraster Batches API
  slug: unraster-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unraster-ai/openapi/unraster-ai-batches-api-openapi.yml
- filename: unraster-ai-conversions-api-openapi.yml
  format: yaml
  label: Unraster Conversions API
  slug: unraster-ai-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unraster-ai/openapi/unraster-ai-conversions-api-openapi.yml
- filename: unraster-ai-decks-api-openapi.yml
  format: yaml
  label: Unraster Decks API
  slug: unraster-ai-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unraster-ai/openapi/unraster-ai-decks-api-openapi.yml
- filename: unraster-ai-jobs-api-openapi.yml
  format: yaml
  label: Unraster Jobs API
  slug: unraster-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unraster-ai/openapi/unraster-ai-jobs-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Unraster Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unraster secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Unraster
provider_slug: unraster-ai
scheme_count: 1
schemes:
- bearerFormat: ur_live_<key>
  description: Unraster API key. Create and manage keys at https://unraster.ai/developers/api-keys.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/unraster-ai-openapi.yml
  type: http
slug: unraster-ai-authentication
source_filename: unraster-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/unraster-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: ur_live_<key>\n  description: Unraster API key. Create and manage keys at https://unraster.ai/developers/api-keys.\n  sources:\n  - openapi/unraster-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/unraster-ai/authentication/unraster-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Image Conversion
- PowerPoint
- SVG
- Document Conversion
- Artificial Intelligence
- MCP
- Presentations
- Vectorization
---
