---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: veterical-com-appointments-api-openapi.yml
  format: yaml
  label: Veterical Appointments API
  slug: veterical-com-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-appointments-api-openapi.yml
- filename: veterical-com-clients-api-openapi.yml
  format: yaml
  label: Veterical Clients API
  slug: veterical-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-clients-api-openapi.yml
- filename: veterical-com-invoices-api-openapi.yml
  format: yaml
  label: Veterical Invoices API
  slug: veterical-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-invoices-api-openapi.yml
- filename: veterical-com-patients-api-openapi.yml
  format: yaml
  label: Veterical Patients API
  slug: veterical-com-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-patients-api-openapi.yml
- filename: veterical-com-payments-api-openapi.yml
  format: yaml
  label: Veterical Payments API
  slug: veterical-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-payments-api-openapi.yml
- filename: veterical-com-vaccinations-api-openapi.yml
  format: yaml
  label: Veterical Vaccinations API
  slug: veterical-com-vaccinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-vaccinations-api-openapi.yml
- filename: veterical-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Veterical Webhook subscriptions API
  slug: veterical-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-webhook-subscriptions-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Veterical Authentication
name_suffix: Authentication
oauth_flows: []
overview: Veterical secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Veterical
provider_slug: veterical-com
scheme_count: 2
schemes:
- description: 'HTTP Basic auth carrying only the API key secret: `Authorization: Basic base64(<key secret>)`.'
  name: apiKey
  scheme: basic
  sources:
  - openapi/veterical-com-openapi.json
  type: http
- description: 'Operator session token issued by the Veterical dashboard: `Authorization: Token <access token>`.'
  in: header
  name: accessToken
  parameter: Authorization
  sources:
  - openapi/veterical-com-openapi.json
  type: apiKey
slug: veterical-com-authentication
source_filename: veterical-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/veterical-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: basic\n  description: 'HTTP Basic auth carrying only the API key secret: `Authorization: Basic base64(<key\n    secret>)`.'\n  sources:\n  - openapi/veterical-com-openapi.json\n- name: accessToken\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Operator session token issued by the Veterical dashboard: `Authorization: Token\n    <access token>`.'\n  sources:\n  - openapi/veterical-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/veterical-com/authentication/veterical-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Veterinary
- Practice Management
- Software
- Cloud
- Healthcare
---
