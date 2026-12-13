---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: datablist-catalog-api-openapi.yml
  format: yaml
  label: Datablist Catalog API
  slug: datablist-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datablist/openapi/datablist-catalog-api-openapi.yml
- filename: datablist-credits-api-openapi.yml
  format: yaml
  label: Datablist Credits API
  slug: datablist-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datablist/openapi/datablist-credits-api-openapi.yml
- filename: datablist-tasks-api-openapi.yml
  format: yaml
  label: Datablist Tasks API
  slug: datablist-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datablist/openapi/datablist-tasks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Datablist Authentication
name_suffix: Authentication
oauth_flows: []
overview: Datablist secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Datablist
provider_slug: datablist
scheme_count: 2
schemes:
- description: Personal API Key, either a new version 2 key or an existing version 1 key, exactly as generated. Datablist handles token exchange and renewal. Send either this header or Authorization, not both.
  in: header
  name: apiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/datablist-openapi.yaml
  type: apiKey
- bearerFormat: JWT
  description: Optional authentication for clients that already have a Datablist access token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/datablist-openapi.yaml
  type: http
slug: datablist-authentication
source_filename: datablist-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: derived\nsource: openapi/datablist-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Personal API Key, either a new version 2 key or an existing version 1 key, exactly\n    as generated. Datablist handles token exchange and renewal. Send either this header or Authorization,\n    not both.\n  sources:\n  - openapi/datablist-openapi.yaml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Optional authentication for clients that already have a Datablist access token.\n  sources:\n  - openapi/datablist-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/datablist/authentication/datablist-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Data Enrichment
- Lead Generation
- B2B
- Software-as-a-Service
---
