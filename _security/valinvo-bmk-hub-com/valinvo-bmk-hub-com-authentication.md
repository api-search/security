---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: valinvo-bmk-hub-com-formats-api-openapi.yml
  format: yaml
  label: Valinvo Formats API
  slug: valinvo-bmk-hub-com-formats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valinvo-bmk-hub-com/openapi/valinvo-bmk-hub-com-formats-api-openapi.yml
- filename: valinvo-bmk-hub-com-invoices-api-openapi.yml
  format: yaml
  label: Valinvo Invoices API
  slug: valinvo-bmk-hub-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valinvo-bmk-hub-com/openapi/valinvo-bmk-hub-com-invoices-api-openapi.yml
- filename: valinvo-bmk-hub-com-validation-api-openapi.yml
  format: yaml
  label: Valinvo Validation API
  slug: valinvo-bmk-hub-com-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valinvo-bmk-hub-com/openapi/valinvo-bmk-hub-com-validation-api-openapi.yml
- filename: valinvo-bmk-hub-com-mcp-api-openapi.yml
  format: yaml
  label: Valinvo MCP Server
  slug: valinvo-bmk-hub-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valinvo-bmk-hub-com/openapi/valinvo-bmk-hub-com-mcp-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Valinvo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Valinvo secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Valinvo
provider_slug: valinvo-bmk-hub-com
scheme_count: 2
schemes:
- description: 'Beta API key, sent as `Authorization: Bearer <key>`. Removes the daily trial limit. Write to hello@bmk-hub.com for one.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/valinvo-bmk-hub-com-openapi.json
  type: http
- description: 'Without an API key: the version of the Terms of Use you accept, currently `1.0`.'
  in: header
  name: acceptTerms
  parameter: X-Accept-Terms
  sources:
  - openapi/valinvo-bmk-hub-com-openapi.json
  type: apiKey
slug: valinvo-bmk-hub-com-authentication
source_filename: valinvo-bmk-hub-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/valinvo-bmk-hub-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Beta API key, sent as `Authorization: Bearer <key>`. Removes the daily trial\n    limit. Write to hello@bmk-hub.com for one.'\n  sources:\n  - openapi/valinvo-bmk-hub-com-openapi.json\n- name: acceptTerms\n  type: apiKey\n  in: header\n  parameter: X-Accept-Terms\n  description: 'Without an API key: the version of the Terms of Use you accept, currently `1.0`.'\n  sources:\n  - openapi/valinvo-bmk-hub-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/valinvo-bmk-hub-com/authentication/valinvo-bmk-hub-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- E-Invoicing
- Validation
- Europe
- MCP
- Peppol
- XRechnung
---
