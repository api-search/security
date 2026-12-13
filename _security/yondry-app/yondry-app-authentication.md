---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: yondry-app-admin-api-openapi.yml
  format: yaml
  label: Yondry Admin API
  slug: yondry-app-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-admin-api-openapi.yml
- filename: yondry-app-app-meta-api-openapi.yml
  format: yaml
  label: Yondry App Meta API
  slug: yondry-app-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-app-meta-api-openapi.yml
- filename: yondry-app-auth-api-openapi.yml
  format: yaml
  label: Yondry Auth API
  slug: yondry-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-auth-api-openapi.yml
- filename: yondry-app-b2b-api-openapi.yml
  format: yaml
  label: Yondry B2b API
  slug: yondry-app-b2b-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-b2b-api-openapi.yml
- filename: yondry-app-billing-api-openapi.yml
  format: yaml
  label: Yondry Billing API
  slug: yondry-app-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-billing-api-openapi.yml
- filename: yondry-app-campaigns-api-openapi.yml
  format: yaml
  label: Yondry Campaigns API
  slug: yondry-app-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-campaigns-api-openapi.yml
- filename: yondry-app-collections-api-openapi.yml
  format: yaml
  label: Yondry Collections API
  slug: yondry-app-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-collections-api-openapi.yml
- filename: yondry-app-debug-api-openapi.yml
  format: yaml
  label: Yondry Debug API
  slug: yondry-app-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-debug-api-openapi.yml
- filename: yondry-app-demo-api-openapi.yml
  format: yaml
  label: Yondry Demo API
  slug: yondry-app-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-demo-api-openapi.yml
- filename: yondry-app-guides-api-openapi.yml
  format: yaml
  label: Yondry Guides API
  slug: yondry-app-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-guides-api-openapi.yml
- filename: yondry-app-places-api-openapi.yml
  format: yaml
  label: Yondry Places API
  slug: yondry-app-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-places-api-openapi.yml
- filename: yondry-app-planner-api-openapi.yml
  format: yaml
  label: Yondry Planner API
  slug: yondry-app-planner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-planner-api-openapi.yml
- filename: yondry-app-privacy-api-openapi.yml
  format: yaml
  label: Yondry Privacy API
  slug: yondry-app-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-privacy-api-openapi.yml
- filename: yondry-app-social-saves-api-openapi.yml
  format: yaml
  label: Yondry Social Saves API
  slug: yondry-app-social-saves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-social-saves-api-openapi.yml
- filename: yondry-app-system-api-openapi.yml
  format: yaml
  label: Yondry System API
  slug: yondry-app-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-system-api-openapi.yml
- filename: yondry-app-tags-api-openapi.yml
  format: yaml
  label: Yondry Tags API
  slug: yondry-app-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-tags-api-openapi.yml
- filename: yondry-app-trip-memories-api-openapi.yml
  format: yaml
  label: Yondry Trip Memories API
  slug: yondry-app-trip-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-trip-memories-api-openapi.yml
- filename: yondry-app-users-api-openapi.yml
  format: yaml
  label: Yondry Users API
  slug: yondry-app-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-users-api-openapi.yml
- filename: yondry-app-visits-api-openapi.yml
  format: yaml
  label: Yondry Visits API
  slug: yondry-app-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yondry-app/openapi/yondry-app-visits-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Yondry Authentication
name_suffix: Authentication
oauth_flows: []
overview: Yondry secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Yondry
provider_slug: yondry-app
scheme_count: 2
schemes:
- in: header
  name: APIKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/yondry-app-openapi.json
  type: apiKey
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/yondry-app-openapi.json
  type: http
slug: yondry-app-authentication
source_filename: yondry-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/yondry-app-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/yondry-app-openapi.json\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/yondry-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/yondry-app/authentication/yondry-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Travel
- Mobile App
- Planning
- London
---
