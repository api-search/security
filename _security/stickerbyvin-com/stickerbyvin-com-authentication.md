---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stickerbyvin-com-bulk-api-openapi.yml
  format: yaml
  label: StickerByVIN Bulk API
  slug: stickerbyvin-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stickerbyvin-com/openapi/stickerbyvin-com-bulk-api-openapi.yml
- filename: stickerbyvin-com-vin-decode-api-openapi.yml
  format: yaml
  label: StickerByVIN VIN decode API
  slug: stickerbyvin-com-vin-decode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stickerbyvin-com/openapi/stickerbyvin-com-vin-decode-api-openapi.yml
- filename: stickerbyvin-com-window-sticker-api-openapi.yml
  format: yaml
  label: StickerByVIN Window sticker API
  slug: stickerbyvin-com-window-sticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stickerbyvin-com/openapi/stickerbyvin-com-window-sticker-api-openapi.yml
- filename: stickerbyvin-com-account-api-openapi.yml
  format: yaml
  label: StickerByVIN Account API
  slug: stickerbyvin-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stickerbyvin-com/openapi/stickerbyvin-com-account-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: StickerByVIN Authentication
name_suffix: Authentication
oauth_flows: []
overview: StickerByVIN secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: StickerByVIN
provider_slug: stickerbyvin-com
scheme_count: 1
schemes:
- description: Your API key, sbv_live_... (free at https://stickerbyvin.com/developers)
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/stickerbyvin-com-openapi.json
  type: http
slug: stickerbyvin-com-authentication
source_filename: stickerbyvin-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/stickerbyvin-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Your API key, sbv_live_... (free at https://stickerbyvin.com/developers)\n  sources:\n  - openapi/stickerbyvin-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/stickerbyvin-com/authentication/stickerbyvin-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- VIN
- Automotive
- Data API
- Window sticker
---
