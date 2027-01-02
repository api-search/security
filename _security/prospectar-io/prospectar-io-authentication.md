---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prospectar-io-catalogo-api-openapi.yml
  format: yaml
  label: Prospectar Catálogo API
  slug: prospectar-io-catalogo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectar-io/openapi/prospectar-io-catalogo-api-openapi.yml
- filename: prospectar-io-funil-api-openapi.yml
  format: yaml
  label: Prospectar Funil API
  slug: prospectar-io-funil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectar-io/openapi/prospectar-io-funil-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Prospectar Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prospectar secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Prospectar
provider_slug: prospectar-io
scheme_count: 1
schemes:
- description: A chave de acesso, que começa com prospectar_.
  name: chave
  scheme: bearer
  sources:
  - openapi/prospectar-io-openapi.yml
  type: http
slug: prospectar-io-authentication
source_filename: prospectar-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/prospectar-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: chave\n  type: http\n  scheme: bearer\n  description: A chave de acesso, que começa com prospectar_.\n  sources:\n  - openapi/prospectar-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/prospectar-io/authentication/prospectar-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- WhatsApp
- Sales Automation
- CRM
- Artificial Intelligence
- MCP
- Lead Generation
- Brazil
---
