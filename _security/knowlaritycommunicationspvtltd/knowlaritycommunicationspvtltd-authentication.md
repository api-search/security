---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: knowlaritycommunicationspvtltd-agents-api-openapi.yml
  format: yaml
  label: Knowlarity Agents API
  slug: knowlaritycommunicationspvtltd-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-agents-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-call-logs-api-openapi.yml
  format: yaml
  label: Knowlarity Call Logs API
  slug: knowlaritycommunicationspvtltd-call-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-call-logs-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-calls-api-openapi.yml
  format: yaml
  label: Knowlarity Calls API
  slug: knowlaritycommunicationspvtltd-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-calls-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-campaigns-api-openapi.yml
  format: yaml
  label: Knowlarity Campaigns API
  slug: knowlaritycommunicationspvtltd-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-campaigns-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-notifications-api-openapi.yml
  format: yaml
  label: Knowlarity Notifications API
  slug: knowlaritycommunicationspvtltd-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-notifications-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-numbers-api-openapi.yml
  format: yaml
  label: Knowlarity Numbers API
  slug: knowlaritycommunicationspvtltd-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-numbers-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-obd-call-center-api-openapi.yml
  format: yaml
  label: Knowlarity OBD Call Center API
  slug: knowlaritycommunicationspvtltd-obd-call-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-obd-call-center-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-phonebook-api-openapi.yml
  format: yaml
  label: Knowlarity Phonebook API
  slug: knowlaritycommunicationspvtltd-phonebook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-phonebook-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-sound-api-openapi.yml
  format: yaml
  label: Knowlarity Sound API
  slug: knowlaritycommunicationspvtltd-sound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-sound-api-openapi.yml
- filename: knowlaritycommunicationspvtltd-tasks-api-openapi.yml
  format: yaml
  label: Knowlarity Tasks API
  slug: knowlaritycommunicationspvtltd-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/openapi/knowlaritycommunicationspvtltd-tasks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Knowlarity Authentication
name_suffix: Authentication
oauth_flows: []
overview: Knowlarity secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Knowlarity
provider_slug: knowlaritycommunicationspvtltd
scheme_count: 2
schemes:
- description: Application access key
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/knowlaritycommunicationspvtltd-openapi.json
  type: apiKey
- description: SuperReceptionist API key (SR_API_KEY)
  in: header
  name: Authorization
  parameter: Authorization
  sources:
  - openapi/knowlaritycommunicationspvtltd-openapi.json
  type: apiKey
slug: knowlaritycommunicationspvtltd-authentication
source_filename: knowlaritycommunicationspvtltd-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: derived\nsource: openapi/knowlaritycommunicationspvtltd-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Application access key\n  sources:\n  - openapi/knowlaritycommunicationspvtltd-openapi.json\n- name: Authorization\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: SuperReceptionist API key (SR_API_KEY)\n  sources:\n  - openapi/knowlaritycommunicationspvtltd-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/knowlaritycommunicationspvtltd/authentication/knowlaritycommunicationspvtltd-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Communications
- Cloud
- Telephony
- Artificial Intelligence
- Enterprise
---
