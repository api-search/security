---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prismclip-com-evidence-api-openapi.yml
  format: yaml
  label: PrismClip Evidence API
  slug: prismclip-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-evidence-api-openapi.yml
- filename: prismclip-com-jobs-api-openapi.yml
  format: yaml
  label: PrismClip Jobs API
  slug: prismclip-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-jobs-api-openapi.yml
- filename: prismclip-com-moments-api-openapi.yml
  format: yaml
  label: PrismClip Moments API
  slug: prismclip-com-moments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-moments-api-openapi.yml
- filename: prismclip-com-projects-api-openapi.yml
  format: yaml
  label: PrismClip Projects API
  slug: prismclip-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-projects-api-openapi.yml
- filename: prismclip-com-rendering-api-openapi.yml
  format: yaml
  label: PrismClip Rendering API
  slug: prismclip-com-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-rendering-api-openapi.yml
- filename: prismclip-com-sources-api-openapi.yml
  format: yaml
  label: PrismClip Sources API
  slug: prismclip-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-sources-api-openapi.yml
- filename: prismclip-com-submissions-api-openapi.yml
  format: yaml
  label: PrismClip Submissions API
  slug: prismclip-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-submissions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PrismClip Authentication
name_suffix: Authentication
oauth_flows: []
overview: PrismClip secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PrismClip
provider_slug: prismclip-com
scheme_count: 1
schemes:
- bearerFormat: PrismClip API key
  description: Create and revoke owner-scoped API keys from your PrismClip account.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/prismclip-com-openapi.json
  type: http
slug: prismclip-com-authentication
source_filename: prismclip-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/prismclip-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: PrismClip API key\n  description: Create and revoke owner-scoped API keys from your PrismClip account.\n  sources:\n  - openapi/prismclip-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/prismclip-com/authentication/prismclip-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Video Editing
- AI Search
- Content Creation
- Software-as-a-Service
- Media
---
