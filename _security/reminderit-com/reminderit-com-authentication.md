---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: reminderit-com-logs-api-openapi.yml
  format: yaml
  label: ReminderIt Logs API
  slug: reminderit-com-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reminderit-com/openapi/reminderit-com-logs-api-openapi.yml
- filename: reminderit-com-recipients-api-openapi.yml
  format: yaml
  label: ReminderIt Recipients API
  slug: reminderit-com-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reminderit-com/openapi/reminderit-com-recipients-api-openapi.yml
- filename: reminderit-com-reminders-api-openapi.yml
  format: yaml
  label: ReminderIt Reminders API
  slug: reminderit-com-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reminderit-com/openapi/reminderit-com-reminders-api-openapi.yml
- filename: reminderit-com-usage-api-openapi.yml
  format: yaml
  label: ReminderIt Usage API
  slug: reminderit-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reminderit-com/openapi/reminderit-com-usage-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ReminderIt Authentication
name_suffix: Authentication
oauth_flows: []
overview: ReminderIt secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ReminderIt
provider_slug: reminderit-com
scheme_count: 1
schemes:
- description: Your ReminderIt API key. Create one at https://reminderit.com/settings?tab=developers. Keys start with 'rmt_'.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/reminderit-com-openapi.yaml
  - openapi/reminderit-com-openapi.yml
  type: apiKey
slug: reminderit-com-authentication
source_filename: reminderit-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/reminderit-com-openapi.yaml, openapi/reminderit-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Your ReminderIt API key. Create one at https://reminderit.com/settings?tab=developers.\n    Keys start with 'rmt_'.\n  sources:\n  - openapi/reminderit-com-openapi.yaml\n  - openapi/reminderit-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/reminderit-com/authentication/reminderit-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Reminder
- WhatsApp
- Voice Call
- Healthcare
- Software-as-a-Service
---
