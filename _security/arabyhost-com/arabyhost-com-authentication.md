---
anonymous_access: false
api_key_in: []
api_specs:
- filename: arabyhost-com-account-api-openapi.yml
  format: yaml
  label: ArabyHost Domain Reseller API Account API
  slug: arabyhost-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arabyhost-com/openapi/arabyhost-com-account-api-openapi.yml
- filename: arabyhost-com-domains-api-openapi.yml
  format: yaml
  label: ArabyHost Domain Reseller API Domains API
  slug: arabyhost-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arabyhost-com/openapi/arabyhost-com-domains-api-openapi.yml
- filename: arabyhost-com-orders-api-openapi.yml
  format: yaml
  label: ArabyHost Domain Reseller API Orders API
  slug: arabyhost-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arabyhost-com/openapi/arabyhost-com-orders-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ArabyHost Domain Reseller API Authentication
name_suffix: Authentication
oauth_flows: []
overview: ArabyHost Domain Reseller API secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ArabyHost Domain Reseller API
provider_slug: arabyhost-com
scheme_count: 1
schemes:
- description: The key from the Domain API page of the ArabyHost panel. Keep it on your server, never in a browser or an app.
  name: bearer
  scheme: bearer
  sources:
  - openapi/arabyhost-com-openapi.yml
  type: http
slug: arabyhost-com-authentication
source_filename: arabyhost-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/arabyhost-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: The key from the Domain API page of the ArabyHost panel. Keep it on your server,\n    never in a browser or an app.\n  sources:\n  - openapi/arabyhost-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/arabyhost-com/authentication/arabyhost-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Domain Reseller
- Egypt
- Arab Region
---
