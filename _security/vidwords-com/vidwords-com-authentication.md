---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: vidwords-com-channels-api-openapi.yml
  format: yaml
  label: VidWords Channels API
  slug: vidwords-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidwords-com/openapi/vidwords-com-channels-api-openapi.yml
- filename: vidwords-com-transcripts-api-openapi.yml
  format: yaml
  label: VidWords Transcripts API
  slug: vidwords-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidwords-com/openapi/vidwords-com-transcripts-api-openapi.yml
- filename: vidwords-com-webhooks-api-openapi.yml
  format: yaml
  label: VidWords Webhooks API
  slug: vidwords-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidwords-com/openapi/vidwords-com-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: VidWords Authentication
name_suffix: Authentication
oauth_flows: []
overview: VidWords secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: VidWords
provider_slug: vidwords-com
scheme_count: 2
schemes:
- description: 'For direct use: `Basic <your-api-token>`. On RapidAPI this is handled automatically by the proxy.'
  in: header
  name: ApiKeyAuth
  parameter: Authorization
  sources:
  - openapi/vidwords-com-openapi.json
  type: apiKey
- description: RapidAPI marketplace traffic only, set by the proxy — never by you. RapidAPI also forwards `x-rapidapi-user` and `x-rapidapi-subscription`; the latter selects the per-call batch cap (BASIC/PRO/ULTRA/MEGA) referenced throughout this spec. RapidAPI traffic is metered by RapidAPI and is not credit-billed.
  in: header
  name: RapidApiProxy
  parameter: x-rapidapi-proxy-secret
  sources:
  - openapi/vidwords-com-openapi.json
  type: apiKey
slug: vidwords-com-authentication
source_filename: vidwords-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vidwords-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'For direct use: `Basic <your-api-token>`. On RapidAPI this is handled automatically\n    by the proxy.'\n  sources:\n  - openapi/vidwords-com-openapi.json\n- name: RapidApiProxy\n  type: apiKey\n  in: header\n  parameter: x-rapidapi-proxy-secret\n  description: RapidAPI marketplace traffic only, set by the proxy — never by you. RapidAPI\n    also forwards `x-rapidapi-user` and `x-rapidapi-subscription`; the latter selects the per-call\n    batch cap (BASIC/PRO/ULTRA/MEGA) referenced throughout this spec. RapidAPI traffic is metered\n    by RapidAPI and is not credit-billed.\n  sources:\n  - openapi/vidwords-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vidwords-com/authentication/vidwords-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Video
- Transcripts
- Artificial Intelligence
- Chrome Extension
---
