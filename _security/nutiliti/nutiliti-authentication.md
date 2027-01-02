---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: nutiliti-bills-api-openapi.yml
  format: yaml
  label: Nutiliti Bills API
  slug: nutiliti-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-bills-api-openapi.yml
- filename: nutiliti-houses-api-openapi.yml
  format: yaml
  label: Nutiliti Houses API
  slug: nutiliti-houses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-houses-api-openapi.yml
- filename: nutiliti-reports-api-openapi.yml
  format: yaml
  label: Nutiliti Reports API
  slug: nutiliti-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-reports-api-openapi.yml
- filename: nutiliti-sandbox-api-openapi.yml
  format: yaml
  label: Nutiliti Sandbox API
  slug: nutiliti-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-sandbox-api-openapi.yml
- filename: nutiliti-utility-accounts-api-openapi.yml
  format: yaml
  label: Nutiliti Utility Accounts API
  slug: nutiliti-utility-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-utility-accounts-api-openapi.yml
- filename: nutiliti-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Nutiliti Webhook Endpoints API
  slug: nutiliti-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-webhook-endpoints-api-openapi.yml
- filename: nutiliti-webhook-events-api-openapi.yml
  format: yaml
  label: Nutiliti Webhook Events API
  slug: nutiliti-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutiliti/openapi/nutiliti-webhook-events-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Nutiliti Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nutiliti secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Nutiliti
provider_slug: nutiliti
scheme_count: 1
schemes:
- in: header
  name: api_key
  parameter: api_key
  sources:
  - openapi/nutiliti-openapi.json
  - openapi/openapi.json
  type: apiKey
slug: nutiliti-authentication
source_filename: nutiliti-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/nutiliti-openapi.json, openapi/openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: api_key\n  type: apiKey\n  in: header\n  parameter: api_key\n  sources:\n  - openapi/nutiliti-openapi.json\n  - openapi/openapi.json\n"
source_yaml_url: https://artifacts.apis.io/nutiliti/authentication/nutiliti-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Utility Management
- Property Management
- Billing
- Real-Time Data
---
