---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wowreveal-com-account-api-openapi.yml
  format: yaml
  label: WowReveal Account API
  slug: wowreveal-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wowreveal-com/openapi/wowreveal-com-account-api-openapi.yml
- filename: wowreveal-com-ai-clipper-api-openapi.yml
  format: yaml
  label: WowReveal AI Clipper API
  slug: wowreveal-com-ai-clipper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wowreveal-com/openapi/wowreveal-com-ai-clipper-api-openapi.yml
- filename: wowreveal-com-ai-studio-api-openapi.yml
  format: yaml
  label: WowReveal AI Studio API
  slug: wowreveal-com-ai-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wowreveal-com/openapi/wowreveal-com-ai-studio-api-openapi.yml
- filename: wowreveal-com-shorts-api-openapi.yml
  format: yaml
  label: WowReveal Shorts API
  slug: wowreveal-com-shorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wowreveal-com/openapi/wowreveal-com-shorts-api-openapi.yml
- filename: wowreveal-com-text-tools-api-openapi.yml
  format: yaml
  label: WowReveal Text tools API
  slug: wowreveal-com-text-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wowreveal-com/openapi/wowreveal-com-text-tools-api-openapi.yml
- filename: wowreveal-com-tools-api-openapi.yml
  format: yaml
  label: WowReveal Tools API
  slug: wowreveal-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wowreveal-com/openapi/wowreveal-com-tools-api-openapi.yml
- filename: wowreveal-com-uploads-api-openapi.yml
  format: yaml
  label: WowReveal Uploads API
  slug: wowreveal-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wowreveal-com/openapi/wowreveal-com-uploads-api-openapi.yml
- filename: wowreveal-com-webhooks-api-openapi.yml
  format: yaml
  label: WowReveal Webhooks API
  slug: wowreveal-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wowreveal-com/openapi/wowreveal-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WowReveal Authentication
name_suffix: Authentication
oauth_flows: []
overview: WowReveal secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WowReveal
provider_slug: wowreveal-com
scheme_count: 1
schemes:
- description: A personal API key (wr_live_…) from Developers in the app.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/wowreveal-com-openapi.json
  type: http
slug: wowreveal-com-authentication
source_filename: wowreveal-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/wowreveal-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A personal API key (wr_live_…) from Developers in the app.\n  sources:\n  - openapi/wowreveal-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/wowreveal-com/authentication/wowreveal-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Video Editing
- AI Voiceover
- Reels
---
