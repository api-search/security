---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: stackscan-com-openapi.yml
  format: yaml
  label: StackScan API
  slug: stackscan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscan-com/openapi/stackscan-com-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: StackScan Authentication
name_suffix: Authentication
oauth_flows: []
overview: StackScan secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: StackScan
provider_slug: stackscan-com
scheme_count: 2
schemes:
- description: Sanctum token from Dashboard → API Tokens
  name: bearer
  scheme: bearer
  sources:
  - openapi/stackscan-com-openapi.yml
  type: http
- description: Workspace tenant UUID from Dashboard → API Tokens
  in: header
  name: tenant
  parameter: X-Tenant-Id
  sources:
  - openapi/stackscan-com-openapi.yml
  type: apiKey
slug: stackscan-com-authentication
source_filename: stackscan-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/stackscan-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Sanctum token from Dashboard → API Tokens\n  sources:\n  - openapi/stackscan-com-openapi.yml\n- name: tenant\n  type: apiKey\n  in: header\n  parameter: X-Tenant-Id\n  description: Workspace tenant UUID from Dashboard → API Tokens\n  sources:\n  - openapi/stackscan-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/stackscan-com/authentication/stackscan-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Technographics
- Lead Generation
- Data Enrichment
- E-Commerce
- Sales Intelligence
---
