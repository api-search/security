---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: fastsaver-io-account-api-openapi.yml
  format: yaml
  label: FastSaver Account API
  slug: fastsaver-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastsaver-io/openapi/fastsaver-io-account-api-openapi.yml
- filename: fastsaver-io-core-api-openapi.yml
  format: yaml
  label: FastSaver Core API
  slug: fastsaver-io-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastsaver-io/openapi/fastsaver-io-core-api-openapi.yml
- filename: fastsaver-io-shazam-api-openapi.yml
  format: yaml
  label: FastSaver Shazam API
  slug: fastsaver-io-shazam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastsaver-io/openapi/fastsaver-io-shazam-api-openapi.yml
- filename: fastsaver-io-youtube-api-openapi.yml
  format: yaml
  label: FastSaver YouTube API
  slug: fastsaver-io-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastsaver-io/openapi/fastsaver-io-youtube-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: FastSaver Authentication
name_suffix: Authentication
oauth_flows: []
overview: FastSaver secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: FastSaver
provider_slug: fastsaver-io
scheme_count: 1
schemes:
- in: header
  name: apiKey
  parameter: X-Api-Key
  sources:
  - openapi/fastsaver-io-openapi.yml
  type: apiKey
slug: fastsaver-io-authentication
source_filename: fastsaver-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/fastsaver-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/fastsaver-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/fastsaver-io/authentication/fastsaver-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Media Download
- Social Media
- YouTube
- Instagram
- TikTok
- Video
- MCP
- Music Recognition
---
