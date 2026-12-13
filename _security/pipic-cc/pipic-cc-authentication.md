---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pipic-cc-compress-api-openapi.yml
  format: yaml
  label: PiPic Compress API
  slug: pipic-cc-compress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipic-cc/openapi/pipic-cc-compress-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PiPic Authentication
name_suffix: Authentication
oauth_flows: []
overview: PiPic secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PiPic
provider_slug: pipic-cc
scheme_count: 1
schemes:
- bearerFormat: pipic_<random>
  description: An opaque token owned by a signed-in PiPic user. A user may create a PAT at https://pipic.cc/account, or an autonomous agent may obtain short-lived access and rotating refresh credentials through the user-approved OAuth Device Grant. Discover it at https://pipic.cc/.well-known/oauth-protected-resource and follow https://pipic.cc/auth.md. No anonymous or service-owned token is issued.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pipic-cc-openapi.json
  type: http
slug: pipic-cc-authentication
source_filename: pipic-cc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pipic-cc-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: pipic_<random>\n  description: An opaque token owned by a signed-in PiPic user. A user may create a PAT at https://pipic.cc/account,\n    or an autonomous agent may obtain short-lived access and rotating refresh credentials through\n    the user-approved OAuth Device Grant. Discover it at https://pipic.cc/.well-known/oauth-protected-resource\n    and follow https://pipic.cc/auth.md. No anonymous or service-owned token is issued.\n  sources:\n  - openapi/pipic-cc-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pipic-cc/authentication/pipic-cc-authentication.yml
summary_line: http · 1 scheme
tags:
- Image Compression
- Open Source
- CLI Tool
- Privacy
---
