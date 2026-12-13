---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: domainguard-getingeniousai-com-actions-api-openapi.yml
  format: yaml
  label: DomainGuard (Ingenious AI) Actions API
  slug: domainguard-getingeniousai-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domainguard-getingeniousai-com/openapi/domainguard-getingeniousai-com-actions-api-openapi.yml
- filename: domainguard-getingeniousai-com-events-api-openapi.yml
  format: yaml
  label: DomainGuard (Ingenious AI) Events API
  slug: domainguard-getingeniousai-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domainguard-getingeniousai-com/openapi/domainguard-getingeniousai-com-events-api-openapi.yml
- filename: domainguard-getingeniousai-com-health-api-openapi.yml
  format: yaml
  label: DomainGuard (Ingenious AI) Health API
  slug: domainguard-getingeniousai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domainguard-getingeniousai-com/openapi/domainguard-getingeniousai-com-health-api-openapi.yml
- filename: domainguard-getingeniousai-com-scans-api-openapi.yml
  format: yaml
  label: DomainGuard (Ingenious AI) Scans API
  slug: domainguard-getingeniousai-com-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domainguard-getingeniousai-com/openapi/domainguard-getingeniousai-com-scans-api-openapi.yml
- filename: domainguard-getingeniousai-com-usage-api-openapi.yml
  format: yaml
  label: DomainGuard (Ingenious AI) Usage API
  slug: domainguard-getingeniousai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domainguard-getingeniousai-com/openapi/domainguard-getingeniousai-com-usage-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: DomainGuard (Ingenious AI) Authentication
name_suffix: Authentication
oauth_flows: []
overview: DomainGuard (Ingenious AI) secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: DomainGuard (Ingenious AI)
provider_slug: domainguard-getingeniousai-com
scheme_count: 2
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/admt-getingeniousai-com-openapi.json
  - openapi/agentblock-getingeniousai-com-openapi.json
  - openapi/domainguard-getingeniousai-com-openapi.json
  type: apiKey
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/agentgate-getingeniousai.com-openapi.json
  type: http
slug: domainguard-getingeniousai-com-authentication
source_filename: domainguard-getingeniousai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/admt-getingeniousai-com-openapi.json, openapi/agentblock-getingeniousai-com-openapi.json,\n  openapi/agentgate-getingeniousai.com-openapi.json, openapi/domainguard-getingeniousai-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/admt-getingeniousai-com-openapi.json\n  - openapi/agentblock-getingeniousai-com-openapi.json\n  - openapi/domainguard-getingeniousai-com-openapi.json\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/agentgate-getingeniousai.com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/domainguard-getingeniousai-com/authentication/domainguard-getingeniousai-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Domain Impersonation
- Certificate Transparency
- Typosquat Monitoring
- DNS CAA
- Phishing Defense
- Small Business Security
---
