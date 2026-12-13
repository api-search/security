---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: copper-webhooks-api-openapi.yml
  format: yaml
  label: Copper Webhooks API
  slug: copper-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-webhooks-api-openapi.yml
- filename: copper-account-api-openapi.yml
  format: yaml
  label: Copper Account API
  slug: copper-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-account-api-openapi.yml
- filename: copper-custom-fields-api-openapi.yml
  format: yaml
  label: Copper Custom Fields API
  slug: copper-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-custom-fields-api-openapi.yml
- filename: copper-field-layouts-api-openapi.yml
  format: yaml
  label: Copper Field Layouts API
  slug: copper-field-layouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-field-layouts-api-openapi.yml
- filename: copper-related-items-api-openapi.yml
  format: yaml
  label: Copper Related Items API
  slug: copper-related-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-related-items-api-openapi.yml
- filename: copper-tags-api-openapi.yml
  format: yaml
  label: Copper Tags API
  slug: copper-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-tags-api-openapi.yml
- filename: copper-activities-api-openapi.yml
  format: yaml
  label: Copper Activities API
  slug: copper-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-activities-api-openapi.yml
- filename: copper-companies-api-openapi.yml
  format: yaml
  label: Copper Companies API
  slug: copper-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-companies-api-openapi.yml
- filename: copper-leads-api-openapi.yml
  format: yaml
  label: Copper Leads API
  slug: copper-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-leads-api-openapi.yml
- filename: copper-opportunities-api-openapi.yml
  format: yaml
  label: Copper Opportunities API
  slug: copper-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-opportunities-api-openapi.yml
- filename: copper-people-api-openapi.yml
  format: yaml
  label: Copper People API
  slug: copper-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-people-api-openapi.yml
- filename: copper-tasks-api-openapi.yml
  format: yaml
  label: Copper Tasks API
  slug: copper-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-tasks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Copper Authentication
name_suffix: Authentication
oauth_flows: []
overview: Copper secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Copper
provider_slug: copper
scheme_count: 3
schemes:
- description: API access token for the user
  in: header
  name: PWAccessToken
  parameter: X-PW-AccessToken
  sources:
  - openapi/copper-developer-api-openapi.yml
  type: apiKey
- description: Application identifier, set to 'developer_api'
  in: header
  name: PWApplication
  parameter: X-PW-Application
  sources:
  - openapi/copper-developer-api-openapi.yml
  type: apiKey
- description: Email address of the API token owner
  in: header
  name: PWUserEmail
  parameter: X-PW-UserEmail
  sources:
  - openapi/copper-developer-api-openapi.yml
  type: apiKey
slug: copper-authentication
source_filename: copper-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/copper-developer-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: PWAccessToken\n  type: apiKey\n  in: header\n  parameter: X-PW-AccessToken\n  description: API access token for the user\n  sources:\n  - openapi/copper-developer-api-openapi.yml\n- name: PWApplication\n  type: apiKey\n  in: header\n  parameter: X-PW-Application\n  description: Application identifier, set to 'developer_api'\n  sources:\n  - openapi/copper-developer-api-openapi.yml\n- name: PWUserEmail\n  type: apiKey\n  in: header\n  parameter: X-PW-UserEmail\n  description: Email address of the API token owner\n  sources:\n  - openapi/copper-developer-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/copper/authentication/copper-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Activities
- Companies
- Contact Relationship Management
- Contacts
- CRM
- Google Workspace
- Leads
- Opportunities
- People
- Project
- Sales
- Task
- Software-as-a-Service
- Marketing
---
