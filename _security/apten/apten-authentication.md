---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: apten-calls-api-openapi.yml
  format: yaml
  label: Apten Calls API
  slug: apten-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-calls-api-openapi.yml
- filename: apten-dnc-api-openapi.yml
  format: yaml
  label: Apten Dnc API
  slug: apten-dnc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-dnc-api-openapi.yml
- filename: apten-events-api-openapi.yml
  format: yaml
  label: Apten Events API
  slug: apten-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-events-api-openapi.yml
- filename: apten-leads-api-openapi.yml
  format: yaml
  label: Apten Leads API
  slug: apten-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-leads-api-openapi.yml
- filename: apten-tags-api-openapi.yml
  format: yaml
  label: Apten Tags API
  slug: apten-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-tags-api-openapi.yml
- filename: apten-usage-api-openapi.yml
  format: yaml
  label: Apten Usage API
  slug: apten-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-usage-api-openapi.yml
- filename: apten-webchat-api-openapi.yml
  format: yaml
  label: Apten Webchat API
  slug: apten-webchat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-webchat-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Apten, Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Apten, Inc. secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Apten, Inc.
provider_slug: apten
scheme_count: 1
schemes:
- in: header
  name: api_key
  parameter: x-api-key
  sources:
  - openapi/apten-openapi.yml
  type: apiKey
slug: apten-authentication
source_filename: apten-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: derived\nsource: openapi/apten-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: api_key\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/apten-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/apten/authentication/apten-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- AI Agents
- Lead Management
- Sales Automation
- SMS
- Voice
- Web Chat
- CRM Integration
- Student Admissions
- Webhook
- Company
---
