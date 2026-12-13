---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scholarmuse-ai-astro-api-openapi.yml
  format: yaml
  label: ScholarMuse Astro API
  slug: scholarmuse-ai-astro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholarmuse-ai/openapi/scholarmuse-ai-astro-api-openapi.yml
- filename: scholarmuse-ai-chem-api-openapi.yml
  format: yaml
  label: ScholarMuse Chem API
  slug: scholarmuse-ai-chem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholarmuse-ai/openapi/scholarmuse-ai-chem-api-openapi.yml
- filename: scholarmuse-ai-earth-api-openapi.yml
  format: yaml
  label: ScholarMuse Earth API
  slug: scholarmuse-ai-earth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholarmuse-ai/openapi/scholarmuse-ai-earth-api-openapi.yml
- filename: scholarmuse-ai-general-api-openapi.yml
  format: yaml
  label: ScholarMuse General API
  slug: scholarmuse-ai-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholarmuse-ai/openapi/scholarmuse-ai-general-api-openapi.yml
- filename: scholarmuse-ai-humanities-api-openapi.yml
  format: yaml
  label: ScholarMuse Humanities API
  slug: scholarmuse-ai-humanities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholarmuse-ai/openapi/scholarmuse-ai-humanities-api-openapi.yml
- filename: scholarmuse-ai-life-api-openapi.yml
  format: yaml
  label: ScholarMuse Life API
  slug: scholarmuse-ai-life-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholarmuse-ai/openapi/scholarmuse-ai-life-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ScholarMuse Authentication
name_suffix: Authentication
oauth_flows: []
overview: ScholarMuse secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ScholarMuse
provider_slug: scholarmuse-ai
scheme_count: 1
schemes:
- description: An API key created under Settings → API Keys.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/scholarmuse-ai-openapi.json
  type: http
slug: scholarmuse-ai-authentication
source_filename: scholarmuse-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/scholarmuse-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An API key created under Settings → API Keys.\n  sources:\n  - openapi/scholarmuse-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/scholarmuse-ai/authentication/scholarmuse-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Academic
- Artificial Intelligence
- Research
- Tools
- Citations
---
