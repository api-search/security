---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: webmatik-ai-audit-api-openapi.yml
  format: yaml
  label: Webmatik Audit API
  slug: webmatik-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webmatik-ai/openapi/webmatik-ai-audit-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Webmatik Authentication
name_suffix: Authentication
oauth_flows: []
overview: Webmatik secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Webmatik
provider_slug: webmatik-ai
scheme_count: 1
schemes:
- description: API key with prefix `wmk_`. Generate at https://webmatik.ai/account.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/webmatik-ai-openapi.yaml
  type: apiKey
slug: webmatik-ai-authentication
source_filename: webmatik-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/webmatik-ai-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key with prefix `wmk_`. Generate at https://webmatik.ai/account.\n  sources:\n  - openapi/webmatik-ai-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/webmatik-ai/authentication/webmatik-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- SEO
- Website Audit
- Growth
---
