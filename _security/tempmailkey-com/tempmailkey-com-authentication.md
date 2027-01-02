---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: tempmailkey-com-domains-api-openapi.yml
  format: yaml
  label: Tempmailkey Domains API
  slug: tempmailkey-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-domains-api-openapi.yml
- filename: tempmailkey-com-health-api-openapi.yml
  format: yaml
  label: Tempmailkey Health API
  slug: tempmailkey-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-health-api-openapi.yml
- filename: tempmailkey-com-inbox-api-openapi.yml
  format: yaml
  label: Tempmailkey Inbox API
  slug: tempmailkey-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-inbox-api-openapi.yml
- filename: tempmailkey-com-limits-api-openapi.yml
  format: yaml
  label: Tempmailkey Limits API
  slug: tempmailkey-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-limits-api-openapi.yml
- filename: tempmailkey-com-messages-api-openapi.yml
  format: yaml
  label: Tempmailkey Messages API
  slug: tempmailkey-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-messages-api-openapi.yml
- filename: tempmailkey-com-openapi-json-api-openapi.yml
  format: yaml
  label: Tempmailkey Openapi.json API
  slug: tempmailkey-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-openapi-json-api-openapi.yml
- filename: tempmailkey-com-paid-api-api-openapi.yml
  format: yaml
  label: Tempmailkey Paid API
  slug: tempmailkey-com-paid-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-paid-api-api-openapi.yml
- filename: tempmailkey-com-tempmailkey-api-api-openapi.yml
  format: yaml
  label: Tempmailkey Tempmailkey API
  slug: tempmailkey-com-tempmailkey-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-tempmailkey-api-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Tempmailkey Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tempmailkey secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Tempmailkey
provider_slug: tempmailkey-com
scheme_count: 2
schemes:
- description: 'The inbox key from POST /api/v1/inbox, as `Authorization: Bearer <key>`.'
  name: inboxKey
  scheme: bearer
  sources:
  - openapi/tempmailkey-com-openapi.json
  type: http
- description: The pack token from POST /api/v1/paid/packs/50 or /api/v1/paid/packs/1000.
  in: header
  name: packToken
  parameter: Paid-Token
  sources:
  - openapi/tempmailkey-com-openapi.json
  type: apiKey
slug: tempmailkey-com-authentication
source_filename: tempmailkey-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: derived\nsource: openapi/tempmailkey-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: inboxKey\n  type: http\n  scheme: bearer\n  description: 'The inbox key from POST /api/v1/inbox, as `Authorization: Bearer <key>`.'\n  sources:\n  - openapi/tempmailkey-com-openapi.json\n- name: packToken\n  type: apiKey\n  in: header\n  parameter: Paid-Token\n  description: The pack token from POST /api/v1/paid/packs/50 or /api/v1/paid/packs/1000.\n  sources:\n  - openapi/tempmailkey-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tempmailkey-com/authentication/tempmailkey-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Email
- Temporary
- Privacy
- API
- Free
---
