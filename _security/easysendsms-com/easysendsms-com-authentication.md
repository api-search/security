---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: easysendsms-com-openapi.yml
  format: yaml
  label: EasySendSMS REST API
  slug: rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easysendsms-com/openapi/easysendsms-com-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: EasySendSMS Authentication
name_suffix: Authentication
oauth_flows: []
overview: EasySendSMS secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: EasySendSMS
provider_slug: easysendsms-com
scheme_count: 1
schemes:
- in: header
  name: ApiKey
  parameter: apikey
  sources:
  - openapi/easysendsms-com-openapi.yml
  type: apiKey
slug: easysendsms-com-authentication
source_filename: easysendsms-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/easysendsms-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: apikey\n  sources:\n  - openapi/easysendsms-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/easysendsms-com/authentication/easysendsms-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- SMS
- Messaging
- Bulk
- Communications
- Company
---
