---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tokcloner-com-clones-api-openapi.yml
  format: yaml
  label: TokCloner Clones API
  slug: tokcloner-com-clones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokcloner-com/openapi/tokcloner-com-clones-api-openapi.yml
- filename: tokcloner-com-credits-api-openapi.yml
  format: yaml
  label: TokCloner Credits API
  slug: tokcloner-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokcloner-com/openapi/tokcloner-com-credits-api-openapi.yml
- filename: tokcloner-com-models-api-openapi.yml
  format: yaml
  label: TokCloner Models API
  slug: tokcloner-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokcloner-com/openapi/tokcloner-com-models-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TokCloner Authentication
name_suffix: Authentication
oauth_flows: []
overview: TokCloner secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TokCloner
provider_slug: tokcloner-com
scheme_count: 1
schemes:
- bearerFormat: tc_live_<64 hex>
  description: API key created at app → Account → AI agents. Keys are scoped and support an optional per-day credit cap.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/openapi.json
  - openapi/tokcloner-com-openapi.json
  type: http
slug: tokcloner-com-authentication
source_filename: tokcloner-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/openapi.json, openapi/tokcloner-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: tc_live_<64 hex>\n  description: API key created at app → Account → AI agents. Keys are scoped and support an\n    optional per-day credit cap.\n  sources:\n  - openapi/openapi.json\n  - openapi/tokcloner-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tokcloner-com/authentication/tokcloner-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Marketing
- Social Media
- Automation
- Video
---
