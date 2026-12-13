---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pixnovia-com-video-generation-api-openapi.yml
  format: yaml
  label: Pixnovia Video Generation API
  slug: pixnovia-com-video-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixnovia-com/openapi/pixnovia-com-video-generation-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Pixnovia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pixnovia secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pixnovia
provider_slug: pixnovia-com
scheme_count: 1
schemes:
- bearerFormat: sk_
  description: API key authentication using Bearer token. Create keys from your dashboard.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/pixnovia-com-openapi.json
  type: http
slug: pixnovia-com-authentication
source_filename: pixnovia-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/pixnovia-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: sk_\n  description: API key authentication using Bearer token. Create keys from your dashboard.\n  sources:\n  - openapi/pixnovia-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pixnovia-com/authentication/pixnovia-com-authentication.yml
summary_line: http · 1 scheme
tags:
- AI Video Generation
- Pay-as-you-go
- Developer API
- Commercial Rights
---
