---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: leegality-api-2-2-api-openapi.yml
  format: yaml
  label: Leegality API 2.2 API
  slug: leegality-api-2-2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leegality/openapi/leegality-api-2-2-api-openapi.yml
- filename: leegality-document-execution-platform-api-openapi.yml
  format: yaml
  label: Leegality Document Execution Platform API
  slug: leegality-document-execution-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leegality/openapi/leegality-document-execution-platform-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Leegality Authentication
name_suffix: Authentication
oauth_flows: []
overview: Leegality secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Leegality
provider_slug: leegality
scheme_count: 1
schemes:
- in: header
  name: X-Auth-Token
  parameter: X-Auth-Token
  sources:
  - openapi/leegality-openapi.json
  type: apiKey
slug: leegality-authentication
source_filename: leegality-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: derived\nsource: openapi/leegality-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: X-Auth-Token\n  type: apiKey\n  in: header\n  parameter: X-Auth-Token\n  sources:\n  - openapi/leegality-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/leegality/authentication/leegality-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- E-Signature
- eStamp
- Document Automation
- Indian Business
- Fintech
---
