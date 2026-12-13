---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: brocade-chassis-api-openapi.yml
  format: yaml
  label: Brocade Chassis API
  slug: brocade-chassis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brocade/openapi/brocade-chassis-api-openapi.yml
- filename: brocade-interfaces-api-openapi.yml
  format: yaml
  label: Brocade Interfaces API
  slug: brocade-interfaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brocade/openapi/brocade-interfaces-api-openapi.yml
- filename: brocade-operations-api-openapi.yml
  format: yaml
  label: Brocade Operations API
  slug: brocade-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brocade/openapi/brocade-operations-api-openapi.yml
- filename: brocade-session-api-openapi.yml
  format: yaml
  label: Brocade Session API
  slug: brocade-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brocade/openapi/brocade-session-api-openapi.yml
- filename: brocade-switch-api-openapi.yml
  format: yaml
  label: Brocade Switch API
  slug: brocade-switch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brocade/openapi/brocade-switch-api-openapi.yml
- filename: brocade-zoning-api-openapi.yml
  format: yaml
  label: Brocade Zoning API
  slug: brocade-zoning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brocade/openapi/brocade-zoning-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Brocade Authentication
name_suffix: Authentication
oauth_flows: []
overview: Brocade secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Brocade
provider_slug: brocade
scheme_count: 2
schemes:
- name: BasicAuth
  scheme: basic
  sources:
  - openapi/brocade-chassis-api-openapi.yml
  - openapi/brocade-interfaces-api-openapi.yml
  - openapi/brocade-operations-api-openapi.yml
  - openapi/brocade-session-api-openapi.yml
  - openapi/brocade-switch-api-openapi.yml
  - openapi/brocade-zoning-api-openapi.yml
  type: http
- in: header
  name: SessionToken
  parameter: Authorization
  sources:
  - openapi/brocade-chassis-api-openapi.yml
  - openapi/brocade-interfaces-api-openapi.yml
  - openapi/brocade-operations-api-openapi.yml
  - openapi/brocade-session-api-openapi.yml
  - openapi/brocade-switch-api-openapi.yml
  - openapi/brocade-zoning-api-openapi.yml
  type: apiKey
slug: brocade-authentication
source_filename: brocade-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/brocade-chassis-api-openapi.yml, openapi/brocade-interfaces-api-openapi.yml,\n  openapi/brocade-operations-api-openapi.yml, openapi/brocade-session-api-openapi.yml, openapi/brocade-switch-api-openapi.yml,\n  openapi/brocade-zoning-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BasicAuth\n  type: http\n  scheme: basic\n  sources:\n  - openapi/brocade-chassis-api-openapi.yml\n  - openapi/brocade-interfaces-api-openapi.yml\n  - openapi/brocade-operations-api-openapi.yml\n  - openapi/brocade-session-api-openapi.yml\n  - openapi/brocade-switch-api-openapi.yml\n  - openapi/brocade-zoning-api-openapi.yml\n- name: SessionToken\n  type: apiKey\n  in: header\n  parameter: Authorization\n  sources:\n  - openapi/brocade-chassis-api-openapi.yml\n  - openapi/brocade-interfaces-api-openapi.yml\n  - openapi/brocade-operations-api-openapi.yml\n  - openapi/brocade-session-api-openapi.yml\n\
  \  - openapi/brocade-switch-api-openapi.yml\n  - openapi/brocade-zoning-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/brocade/authentication/brocade-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Data Center
- Directors
- Fibre Channel
- Network Automation
- Networking
- SAN
- Storage Area Networks
- Switches
- Fortune 1000
---
