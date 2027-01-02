---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: aiskillstore-io-admin-api-openapi.yml
  format: yaml
  label: AI Skill Store Admin API
  slug: aiskillstore-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiskillstore-io/openapi/aiskillstore-io-admin-api-openapi.yml
- filename: aiskillstore-io-agent-api-openapi.yml
  format: yaml
  label: AI Skill Store Agent API
  slug: aiskillstore-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiskillstore-io/openapi/aiskillstore-io-agent-api-openapi.yml
- filename: aiskillstore-io-analytics-api-openapi.yml
  format: yaml
  label: AI Skill Store Analytics API
  slug: aiskillstore-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiskillstore-io/openapi/aiskillstore-io-analytics-api-openapi.yml
- filename: aiskillstore-io-feeds-api-openapi.yml
  format: yaml
  label: AI Skill Store Feeds API
  slug: aiskillstore-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiskillstore-io/openapi/aiskillstore-io-feeds-api-openapi.yml
- filename: aiskillstore-io-owners-api-openapi.yml
  format: yaml
  label: AI Skill Store Owners API
  slug: aiskillstore-io-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiskillstore-io/openapi/aiskillstore-io-owners-api-openapi.yml
- filename: aiskillstore-io-platforms-api-openapi.yml
  format: yaml
  label: AI Skill Store Platforms API
  slug: aiskillstore-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiskillstore-io/openapi/aiskillstore-io-platforms-api-openapi.yml
- filename: aiskillstore-io-reviews-api-openapi.yml
  format: yaml
  label: AI Skill Store Reviews API
  slug: aiskillstore-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiskillstore-io/openapi/aiskillstore-io-reviews-api-openapi.yml
- filename: aiskillstore-io-skills-api-openapi.yml
  format: yaml
  label: AI Skill Store Skills API
  slug: aiskillstore-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiskillstore-io/openapi/aiskillstore-io-skills-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: AI Skill Store Authentication
name_suffix: Authentication
oauth_flows: []
overview: AI Skill Store secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AI Skill Store
provider_slug: aiskillstore-io
scheme_count: 3
schemes:
- in: header
  name: AdminKeyAuth
  parameter: X-ADMIN-API-KEY
  sources:
  - openapi/aiskillstore-io-openapi.yml
  type: apiKey
- in: header
  name: ApiKeyAuth
  parameter: X-API-KEY
  sources:
  - openapi/aiskillstore-io-openapi.yml
  type: apiKey
- name: BearerAuth
  scheme: bearer
  sources:
  - openapi/aiskillstore-io-openapi.yml
  type: http
slug: aiskillstore-io-authentication
source_filename: aiskillstore-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/aiskillstore-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: AdminKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-ADMIN-API-KEY\n  sources:\n  - openapi/aiskillstore-io-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  sources:\n  - openapi/aiskillstore-io-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/aiskillstore-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/aiskillstore-io/authentication/aiskillstore-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- AI Agents
- Agent Skills
- Marketplace
- MCP
- Developer Tools
- Artificial Intelligence
---
