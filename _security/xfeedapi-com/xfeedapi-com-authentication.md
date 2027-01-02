---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: xfeedapi-com-openapi.yml
  format: yaml
  label: XFeedAPI REST API
  slug: xfeedapi-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfeedapi-com/openapi/xfeedapi-com-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: XFeedAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: XFeedAPI secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: XFeedAPI
provider_slug: xfeedapi-com
scheme_count: 2
schemes:
- description: 'Pass your xf_ API key as Authorization: Bearer xf_...'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/xfeedapi-com-openapi.yml
  type: http
- description: Pass your xf_ API key in the X-API-Key header.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/xfeedapi-com-openapi.yml
  type: apiKey
slug: xfeedapi-com-authentication
source_filename: xfeedapi-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/xfeedapi-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'Pass your xf_ API key as Authorization: Bearer xf_...'\n  sources:\n  - openapi/xfeedapi-com-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Pass your xf_ API key in the X-API-Key header.\n  sources:\n  - openapi/xfeedapi-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/xfeedapi-com/authentication/xfeedapi-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Social Media
- X
- Twitter
- Data
- MCP
- Search
- Read Only
---
