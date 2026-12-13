---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: studio99-app-fonts-api-openapi.yml
  format: yaml
  label: Studio99 Fonts API
  slug: studio99-app-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-fonts-api-openapi.yml
- filename: studio99-app-generate-api-openapi.yml
  format: yaml
  label: Studio99 Generate API
  slug: studio99-app-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-generate-api-openapi.yml
- filename: studio99-app-library-api-openapi.yml
  format: yaml
  label: Studio99 Library API
  slug: studio99-app-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-library-api-openapi.yml
- filename: studio99-app-meta-api-openapi.yml
  format: yaml
  label: Studio99 Meta API
  slug: studio99-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-meta-api-openapi.yml
- filename: studio99-app-render-api-openapi.yml
  format: yaml
  label: Studio99 Render API
  slug: studio99-app-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studio99-app/openapi/studio99-app-render-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Studio99 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Studio99 secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Studio99
provider_slug: studio99-app
scheme_count: 2
schemes:
- description: Create keys at https://accounts.studio99.app/dashboard/products/studio99-api
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/studio99-app-openapi.json
  type: apiKey
- description: The same API key, sent as a Bearer token.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/studio99-app-openapi.json
  type: http
slug: studio99-app-authentication
source_filename: studio99-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/studio99-app-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Create keys at https://accounts.studio99.app/dashboard/products/studio99-api\n  sources:\n  - openapi/studio99-app-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: The same API key, sent as a Bearer token.\n  sources:\n  - openapi/studio99-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/studio99-app/authentication/studio99-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Typography
- Calligraphy
- Design Editor
- Indian Scripts
- Templates
---
