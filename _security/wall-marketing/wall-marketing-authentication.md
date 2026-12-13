---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wall-marketing-account-api-openapi.yml
  format: yaml
  label: Wall Marketing Account API
  slug: wall-marketing-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-account-api-openapi.yml
- filename: wall-marketing-bookings-api-openapi.yml
  format: yaml
  label: Wall Marketing Bookings API
  slug: wall-marketing-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-bookings-api-openapi.yml
- filename: wall-marketing-creatives-api-openapi.yml
  format: yaml
  label: Wall Marketing Creatives API
  slug: wall-marketing-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-creatives-api-openapi.yml
- filename: wall-marketing-quotes-api-openapi.yml
  format: yaml
  label: Wall Marketing Quotes API
  slug: wall-marketing-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-quotes-api-openapi.yml
- filename: wall-marketing-venues-api-openapi.yml
  format: yaml
  label: Wall Marketing Venues API
  slug: wall-marketing-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-venues-api-openapi.yml
- filename: wall-marketing-webhooks-api-openapi.yml
  format: yaml
  label: Wall Marketing Webhooks API
  slug: wall-marketing-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wall-marketing/openapi/wall-marketing-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Wall Marketing Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wall Marketing secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Wall Marketing
provider_slug: wall-marketing
scheme_count: 1
schemes:
- description: wm_live_…, wm_test_… or an OAuth access token.
  name: bearer
  scheme: bearer
  sources:
  - openapi/wall-marketing-openapi.json
  type: http
slug: wall-marketing-authentication
source_filename: wall-marketing-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/wall-marketing-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: wm_live_…, wm_test_… or an OAuth access token.\n  sources:\n  - openapi/wall-marketing-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/wall-marketing/authentication/wall-marketing-authentication.yml
summary_line: http · 1 scheme
tags:
- Advertising
- Digital Out Of Home
- Marketing
- Venue
---
