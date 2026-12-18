---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: eden-farm-address-api-openapi.yml
  format: yaml
  label: Eden Farm Address API
  slug: eden-farm-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-farm/openapi/eden-farm-address-api-openapi.yml
- filename: eden-farm-area-api-openapi.yml
  format: yaml
  label: Eden Farm Area API
  slug: eden-farm-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-farm/openapi/eden-farm-area-api-openapi.yml
- filename: eden-farm-delivery-api-openapi.yml
  format: yaml
  label: Eden Farm Delivery API
  slug: eden-farm-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-farm/openapi/eden-farm-delivery-api-openapi.yml
- filename: eden-farm-product-api-openapi.yml
  format: yaml
  label: Eden Farm Product API
  slug: eden-farm-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-farm/openapi/eden-farm-product-api-openapi.yml
- filename: eden-farm-sales-api-openapi.yml
  format: yaml
  label: Eden Farm Sales API
  slug: eden-farm-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-farm/openapi/eden-farm-sales-api-openapi.yml
- filename: eden-farm-transaction-history-api-openapi.yml
  format: yaml
  label: Eden Farm Transaction History API
  slug: eden-farm-transaction-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-farm/openapi/eden-farm-transaction-history-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Eden Farm Authentication
name_suffix: Authentication
oauth_flows: []
overview: Eden Farm secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Eden Farm
provider_slug: eden-farm
scheme_count: 3
schemes:
- in: header
  name: apiKey
  parameter: api-key
  sources:
  - openapi/eden-farm-openapi.yml
  - https://apidoc.edenfarm.id/
  type: apiKey
- in: header
  name: secretKey
  parameter: secret-key
  sources:
  - openapi/eden-farm-openapi.yml
  - https://apidoc.edenfarm.id/
  type: apiKey
- description: Platform identifier issued by Eden Farm
  in: header
  name: platform
  parameter: platform
  sources:
  - openapi/eden-farm-openapi.yml
  - https://apidoc.edenfarm.id/
  type: apiKey
slug: eden-farm-authentication
source_filename: eden-farm-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://apidoc.edenfarm.id/\ndocs: https://apidoc.edenfarm.id/\nnote: Read from the \"Authentication\" section of the Open API Eden Farm Postman documentation (collection saved at openapi/_original/eden-farm-open-api.postman_collection.json). The docs say \"We are using api-key, secret-key, and platform to authenticate our Users that you will get from our internal team.\" All three headers are sent on every request; there is no self-serve key issuance and no OAuth.\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  credential_issuance: issued by Eden Farm's internal team (no self-serve signup documented)\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: api-key\n  sources:\n  - openapi/eden-farm-openapi.yml\n  - https://apidoc.edenfarm.id/\n- name: secretKey\n  type: apiKey\n  in: header\n  parameter: secret-key\n  sources:\n  - openapi/eden-farm-openapi.yml\n  - https://apidoc.edenfarm.id/\n\
  - name: platform\n  type: apiKey\n  in: header\n  parameter: platform\n  description: Platform identifier issued by Eden Farm\n  sources:\n  - openapi/eden-farm-openapi.yml\n  - https://apidoc.edenfarm.id/\n"
source_yaml_url: https://artifacts.apis.io/eden-farm/authentication/eden-farm-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Company
- Agriculture
- Agritech
- Supply Chain
- Food
- Grocery
- B2B
- Restaurants
- Indonesia
---
