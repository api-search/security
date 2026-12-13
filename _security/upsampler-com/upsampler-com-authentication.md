---
anonymous_access: false
api_key_in: []
api_specs:
- filename: upsampler-com-files-api-openapi.yml
  format: yaml
  label: Upsampler Files API
  slug: upsampler-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-files-api-openapi.yml
- filename: upsampler-com-image-upscale-api-openapi.yml
  format: yaml
  label: Upsampler Image upscale API
  slug: upsampler-com-image-upscale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-image-upscale-api-openapi.yml
- filename: upsampler-com-jobs-api-openapi.yml
  format: yaml
  label: Upsampler Jobs API
  slug: upsampler-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-jobs-api-openapi.yml
- filename: upsampler-com-utilities-api-openapi.yml
  format: yaml
  label: Upsampler Utilities API
  slug: upsampler-com-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-utilities-api-openapi.yml
- filename: upsampler-com-video-upscale-api-openapi.yml
  format: yaml
  label: Upsampler Video upscale API
  slug: upsampler-com-video-upscale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-video-upscale-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Upsampler Authentication
name_suffix: Authentication
oauth_flows: []
overview: Upsampler secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Upsampler
provider_slug: upsampler-com
scheme_count: 1
schemes:
- description: 'Your API key, as `Authorization: Bearer <key>`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/upsampler-com-openapi.json
  type: http
slug: upsampler-com-authentication
source_filename: upsampler-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/upsampler-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your API key, as `Authorization: Bearer <key>`.'\n  sources:\n  - openapi/upsampler-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/upsampler-com/authentication/upsampler-com-authentication.yml
summary_line: http · 1 scheme
tags:
- AI Image Generation
- AI Video Generation
- Image Upscaling
- Video Upscaling
- Creators
- Pay-as-you-go
---
