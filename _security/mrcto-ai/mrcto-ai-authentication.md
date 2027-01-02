---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mrcto-ai-businesses-api-openapi.yml
  format: yaml
  label: Mr CTO Businesses API
  slug: mrcto-ai-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrcto-ai/openapi/mrcto-ai-businesses-api-openapi.yml
- filename: mrcto-ai-categories-api-openapi.yml
  format: yaml
  label: Mr CTO Categories API
  slug: mrcto-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrcto-ai/openapi/mrcto-ai-categories-api-openapi.yml
- filename: mrcto-ai-count-api-openapi.yml
  format: yaml
  label: Mr CTO Count API
  slug: mrcto-ai-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrcto-ai/openapi/mrcto-ai-count-api-openapi.yml
- filename: mrcto-ai-search-api-openapi.yml
  format: yaml
  label: Mr CTO Search API
  slug: mrcto-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrcto-ai/openapi/mrcto-ai-search-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Mr CTO Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mr CTO secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Mr CTO
provider_slug: mrcto-ai
scheme_count: 1
schemes:
- description: Optional. Paid key, pl_...
  name: bearer
  scheme: bearer
  sources:
  - openapi/mrcto-ai-plainlist-openapi.yml
  type: http
slug: mrcto-ai-authentication
source_filename: mrcto-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/mrcto-ai-plainlist-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Optional. Paid key, pl_...\n  sources:\n  - openapi/mrcto-ai-plainlist-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/mrcto-ai/authentication/mrcto-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Business Data
- Business Directory
- Local Business
- MCP
- Open Data
- Lead Lists
- Search
---
