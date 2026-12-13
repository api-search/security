---
anonymous_access: false
api_key_in: []
api_specs:
- filename: videoupscaler-co-account-api-openapi.yml
  format: yaml
  label: VideoUpscaler Account API
  slug: videoupscaler-co-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videoupscaler-co/openapi/videoupscaler-co-account-api-openapi.yml
- filename: videoupscaler-co-tasks-api-openapi.yml
  format: yaml
  label: VideoUpscaler Tasks API
  slug: videoupscaler-co-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videoupscaler-co/openapi/videoupscaler-co-tasks-api-openapi.yml
- filename: videoupscaler-co-uploads-api-openapi.yml
  format: yaml
  label: VideoUpscaler Uploads API
  slug: videoupscaler-co-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videoupscaler-co/openapi/videoupscaler-co-uploads-api-openapi.yml
- filename: videoupscaler-co-upscale-api-openapi.yml
  format: yaml
  label: VideoUpscaler Upscale API
  slug: videoupscaler-co-upscale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videoupscaler-co/openapi/videoupscaler-co-upscale-api-openapi.yml
auth_types: []
description: Authenticate every VideoUpscaler API request with a secret API key in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VideoUpscaler Authentication
name_suffix: Authentication
oauth_flows: []
overview: VideoUpscaler declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VideoUpscaler
provider_slug: videoupscaler-co
scheme_count: 1
schemes:
- evidence: 'Every request needs an API key, sent as a bearer token:'
  header: Authorization
  how_to_obtain: Create keys in Settings → API Keys (https://videoupscaler.co/sign-in?callbackUrl=%2Fsettings%2Fapikeys).
  location: header
  name: API Key
  type: apiKey
slug: videoupscaler-co-authentication
source_filename: videoupscaler-co-authentication.yml
source_heading: Authentication Profile
source_url: https://videoupscaler.co/docs/authentication.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://videoupscaler.co/docs/authentication.md\nsources:\n- https://videoupscaler.co/docs/authentication.md\n- https://videoupscaler.co/docs/authentication\ndescription: Authenticate every VideoUpscaler API request with a secret API key in the Authorization header.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Every request needs an API key, sent as a bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys in Settings → API Keys (https://videoupscaler.co/sign-in?callbackUrl=%2Fsettings%2Fapikeys).\ndocs: https://videoupscaler.co/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/videoupscaler-co/authentication/videoupscaler-co-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Video
- Upscaling
- Online
- Media
---
