---
anonymous_access: false
api_key_in: []
api_specs:
- filename: drymerge-agent-api-openapi.yml
  format: yaml
  label: DryMerge Agent API
  slug: drymerge-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drymerge/openapi/drymerge-agent-api-openapi.yml
- filename: drymerge-generate-api-openapi.yml
  format: yaml
  label: DryMerge Generate API
  slug: drymerge-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drymerge/openapi/drymerge-generate-api-openapi.yml
- filename: drymerge-tenant-api-openapi.yml
  format: yaml
  label: DryMerge Tenant API
  slug: drymerge-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drymerge/openapi/drymerge-tenant-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: DryMerge Authentication
name_suffix: Authentication
oauth_flows: []
overview: DryMerge secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: DryMerge
provider_slug: drymerge
scheme_count: 1
schemes:
- name: apiKeyAuth
  scheme: bearer
  sources:
  - openapi/drymerge-openapi.yml
  type: http
slug: drymerge-authentication
source_filename: drymerge-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: openapi/drymerge-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKeyAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/drymerge-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/drymerge/authentication/drymerge-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- CRM
- Sales Automation
- Data Entry Automation
- Integrations
---
