---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: heatgpu-com-account-api-openapi.yml
  format: yaml
  label: Heat Data Account API
  slug: heatgpu-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-account-api-openapi.yml
- filename: heatgpu-com-admin-api-openapi.yml
  format: yaml
  label: Heat Data Admin API
  slug: heatgpu-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-admin-api-openapi.yml
- filename: heatgpu-com-approvals-api-openapi.yml
  format: yaml
  label: Heat Data Approvals API
  slug: heatgpu-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-approvals-api-openapi.yml
- filename: heatgpu-com-audit-api-openapi.yml
  format: yaml
  label: Heat Data Audit API
  slug: heatgpu-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-audit-api-openapi.yml
- filename: heatgpu-com-billing-api-openapi.yml
  format: yaml
  label: Heat Data Billing API
  slug: heatgpu-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-billing-api-openapi.yml
- filename: heatgpu-com-devices-api-openapi.yml
  format: yaml
  label: Heat Data Devices API
  slug: heatgpu-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-devices-api-openapi.yml
- filename: heatgpu-com-health-api-openapi.yml
  format: yaml
  label: Heat Data Health API
  slug: heatgpu-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-health-api-openapi.yml
- filename: heatgpu-com-jobs-api-openapi.yml
  format: yaml
  label: Heat Data Jobs API
  slug: heatgpu-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-jobs-api-openapi.yml
- filename: heatgpu-com-llms-txt-api-openapi.yml
  format: yaml
  label: Heat Data Llms.txt API
  slug: heatgpu-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-llms-txt-api-openapi.yml
- filename: heatgpu-com-menu-api-openapi.yml
  format: yaml
  label: Heat Data Menu API
  slug: heatgpu-com-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-menu-api-openapi.yml
- filename: heatgpu-com-oauth-api-openapi.yml
  format: yaml
  label: Heat Data OAuth API
  slug: heatgpu-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-oauth-api-openapi.yml
- filename: heatgpu-com-privacy-api-openapi.yml
  format: yaml
  label: Heat Data Privacy API
  slug: heatgpu-com-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-privacy-api-openapi.yml
- filename: heatgpu-com-s-api-openapi.yml
  format: yaml
  label: Heat Data S API
  slug: heatgpu-com-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-s-api-openapi.yml
- filename: heatgpu-com-services-api-openapi.yml
  format: yaml
  label: Heat Data Services API
  slug: heatgpu-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-services-api-openapi.yml
- filename: heatgpu-com-signup-api-openapi.yml
  format: yaml
  label: Heat Data Signup API
  slug: heatgpu-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-signup-api-openapi.yml
- filename: heatgpu-com-terms-api-openapi.yml
  format: yaml
  label: Heat Data Terms API
  slug: heatgpu-com-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-terms-api-openapi.yml
- filename: heatgpu-com-tools-api-openapi.yml
  format: yaml
  label: Heat Data Tools API
  slug: heatgpu-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-tools-api-openapi.yml
- filename: heatgpu-com-uploads-api-openapi.yml
  format: yaml
  label: Heat Data Uploads API
  slug: heatgpu-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-uploads-api-openapi.yml
- filename: heatgpu-com-usage-api-openapi.yml
  format: yaml
  label: Heat Data Usage API
  slug: heatgpu-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-usage-api-openapi.yml
- filename: heatgpu-com-well-known-api-openapi.yml
  format: yaml
  label: Heat Data .well Known API
  slug: heatgpu-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatgpu-com/openapi/heatgpu-com-well-known-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Heat Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: Heat Data secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Heat Data
provider_slug: heatgpu-com
scheme_count: 2
schemes:
- description: コンソールで発行した API キー（hgc_ で始まる）
  name: bearer
  scheme: bearer
  sources:
  - openapi/heatgpu-com-openapi.json
  - openapi/heatgpu-openapi.json
  type: http
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/heatgpu-com-openapi.json
  - openapi/heatgpu-openapi.json
  type: apiKey
slug: heatgpu-com-authentication
source_filename: heatgpu-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: derived\nsource: openapi/heatgpu-com-openapi.json, openapi/heatgpu-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: コンソールで発行した API キー（hgc_ で始まる）\n  sources:\n  - openapi/heatgpu-com-openapi.json\n  - openapi/heatgpu-openapi.json\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/heatgpu-com-openapi.json\n  - openapi/heatgpu-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/heatgpu-com/authentication/heatgpu-com-authentication.yml
summary_line: apiKey/http · header apiKey · 2 schemes
tags:
- Company
- AI
- ImageGeneration
- PDF
- DataExport
---
