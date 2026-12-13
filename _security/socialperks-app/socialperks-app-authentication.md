---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: socialperks-app-ai-api-openapi.yml
  format: yaml
  label: Social Perks AI API
  slug: socialperks-app-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialperks-app/openapi/socialperks-app-ai-api-openapi.yml
- filename: socialperks-app-auth-api-openapi.yml
  format: yaml
  label: Social Perks Auth API
  slug: socialperks-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialperks-app/openapi/socialperks-app-auth-api-openapi.yml
- filename: socialperks-app-campaigns-api-openapi.yml
  format: yaml
  label: Social Perks Campaigns API
  slug: socialperks-app-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialperks-app/openapi/socialperks-app-campaigns-api-openapi.yml
- filename: socialperks-app-infrastructure-api-openapi.yml
  format: yaml
  label: Social Perks Infrastructure API
  slug: socialperks-app-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialperks-app/openapi/socialperks-app-infrastructure-api-openapi.yml
- filename: socialperks-app-reference-api-openapi.yml
  format: yaml
  label: Social Perks Reference API
  slug: socialperks-app-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialperks-app/openapi/socialperks-app-reference-api-openapi.yml
- filename: socialperks-app-submissions-api-openapi.yml
  format: yaml
  label: Social Perks Submissions API
  slug: socialperks-app-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialperks-app/openapi/socialperks-app-submissions-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Social Perks Authentication
name_suffix: Authentication
oauth_flows: []
overview: Social Perks secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Social Perks
provider_slug: socialperks-app
scheme_count: 2
schemes:
- description: API key (sp_live_... or sp_test_...). Recommended for agents.
  in: header
  name: ApiKey
  parameter: x-api-key
  sources:
  - openapi/socialperks-app-openapi.yml
  type: apiKey
- bearerFormat: JWT
  description: JWT issued by /api/v1/auth.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/socialperks-app-openapi.yml
  type: http
slug: socialperks-app-authentication
source_filename: socialperks-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/socialperks-app-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API key (sp_live_... or sp_test_...). Recommended for agents.\n  sources:\n  - openapi/socialperks-app-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: JWT issued by /api/v1/auth.\n  sources:\n  - openapi/socialperks-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/socialperks-app/authentication/socialperks-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Marketing
- Social Media
- Customer Loyalty
- Software-as-a-Service
- San Francisco
---
