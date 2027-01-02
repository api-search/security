---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 46elks-mms-api-openapi.yml
  format: yaml
  label: 46elks MMS API
  slug: 46elks-mms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-mms-api-openapi.yml
- filename: 46elks-numbers-api-openapi.yml
  format: yaml
  label: 46elks Numbers API
  slug: 46elks-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-numbers-api-openapi.yml
- filename: 46elks-sms-api-openapi.yml
  format: yaml
  label: 46elks SMS API
  slug: 46elks-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-sms-api-openapi.yml
- filename: 46elks-account-api-openapi.yml
  format: yaml
  label: 46elks AB Account API
  slug: 46elks-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-account-api-openapi.yml
- filename: 46elks-calls-api-openapi.yml
  format: yaml
  label: 46elks AB Calls API
  slug: 46elks-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-calls-api-openapi.yml
- filename: 46elks-media-api-openapi.yml
  format: yaml
  label: 46elks AB Media API
  slug: 46elks-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-media-api-openapi.yml
- filename: 46elks-sub-account-api-openapi.yml
  format: yaml
  label: 46elks AB Sub Account API
  slug: 46elks-sub-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-sub-account-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: 46elks AB Authentication
name_suffix: Authentication
oauth_flows: []
overview: 46elks AB secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 46elks AB
provider_slug: 46elks
scheme_count: 1
schemes:
- description: HTTP Basic authentication using your 46elks API username and API password from the dashboard.
  name: basicAuth
  scheme: basic
  sources:
  - openapi/46elks-openapi.yml
  type: http
slug: 46elks-authentication
source_filename: 46elks-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/46elks-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  description: HTTP Basic authentication using your 46elks API username and API password from\n    the dashboard.\n  sources:\n  - openapi/46elks-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/46elks/authentication/46elks-authentication.yml
summary_line: http · 1 scheme
tags:
- CPaaS
- SMS
- MMS
- Voice
- Messaging
- Phone Numbers
- Communications
- Sweden
---
