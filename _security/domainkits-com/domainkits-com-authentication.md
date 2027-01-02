---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: domainkits-com-openapi.yml
  format: yaml
  label: DomainKits REST API
  slug: domainkits-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domainkits-com/openapi/domainkits-com-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: DomainKits Authentication
name_suffix: Authentication
oauth_flows: []
overview: DomainKits secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: DomainKits
provider_slug: domainkits-com
scheme_count: 2
schemes:
- description: 'API key as bearer token: Authorization: Bearer dk_xxx'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/domainkits-com-openapi.yml
  type: http
- description: API key in a custom header.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/domainkits-com-openapi.yml
  type: apiKey
slug: domainkits-com-authentication
source_filename: domainkits-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/domainkits-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key as bearer token: Authorization: Bearer dk_xxx'\n  sources:\n  - openapi/domainkits-com-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key in a custom header.\n  sources:\n  - openapi/domainkits-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/domainkits-com/authentication/domainkits-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Domain
- Search
- Data
- Investment
- Marketing
- WHOIS
- DNS
- Brand Protection
- MCP
---
