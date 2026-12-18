---
anonymous_access: false
api_key_in: []
api_specs:
- filename: floweq-checks-api-openapi.yml
  format: yaml
  label: FlowEQ Checks API
  slug: floweq-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/floweq/openapi/floweq-checks-api-openapi.yml
- filename: floweq-connections-api-openapi.yml
  format: yaml
  label: FlowEQ Connections API
  slug: floweq-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/floweq/openapi/floweq-connections-api-openapi.yml
- filename: floweq-events-api-openapi.yml
  format: yaml
  label: FlowEQ Events API
  slug: floweq-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/floweq/openapi/floweq-events-api-openapi.yml
- filename: floweq-records-api-openapi.yml
  format: yaml
  label: FlowEQ Records API
  slug: floweq-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/floweq/openapi/floweq-records-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FlowEQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: FlowEQ secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: FlowEQ
provider_slug: floweq
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: 'Enter your bearer token in the format: Bearer {token}'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/floweq-external-api-v1-openapi.yml
  type: http
slug: floweq-authentication
source_filename: floweq-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://support.floweq.com/api/introduction\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Enter your bearer token in the format: Bearer {token}'\n  sources:\n  - openapi/floweq-external-api-v1-openapi.yml\ndocs: https://support.floweq.com/api/introduction\nkey_management:\n  issuance: self-serve\n  where: https://app.floweq.com/profile\n  text: You can generate an API key through your profile page. API keys are associated to the individual user in FlowEQ.\nnote: 'The Legacy and Beta specs declare security bearerAuth without defining the scheme in components; the External API v1\n  spec defines it (http bearer, JWT). Record-scoped temporary tokens: POST /records/{record}/tokens, expires_in max 2,592,000\n  seconds (30 days), default 86,400.'\n"
source_yaml_url: https://artifacts.apis.io/floweq/authentication/floweq-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Workflow Automation
- No-Code
- Decision Trees
- Customer Service
- Process Management
- Salesforce
- Zendesk
---
