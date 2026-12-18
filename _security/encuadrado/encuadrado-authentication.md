---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: encuadrado-horarios-disponibles-api-openapi.yml
  format: yaml
  label: Encuadrado Horarios disponibles API
  slug: encuadrado-horarios-disponibles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encuadrado/openapi/encuadrado-horarios-disponibles-api-openapi.yml
- filename: encuadrado-reservas-api-openapi.yml
  format: yaml
  label: Encuadrado Reservas API
  slug: encuadrado-reservas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encuadrado/openapi/encuadrado-reservas-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Encuadrado Authentication
name_suffix: Authentication
oauth_flows: []
overview: Encuadrado secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Encuadrado
provider_slug: encuadrado
scheme_count: 1
schemes:
- description: API key emitida para la cuenta del profesional
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/encuadrado-openapi.yml
  - https://encuadrado.com/api/public/v1/openapi.json
  type: apiKey
slug: encuadrado-authentication
source_filename: encuadrado-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://ayuda.encuadrado.com/es/articles/15651081-empezar-a-usar-la-api-publica-de-encuadrado\ndocs: https://ayuda.encuadrado.com/es/articles/15651081-empezar-a-usar-la-api-publica-de-encuadrado\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key emitida para la cuenta del profesional\n  sources:\n  - openapi/encuadrado-openapi.yml\n  - https://encuadrado.com/api/public/v1/openapi.json\nissuance: >-\n  Keys are issued per professional account. Per the help article, the professional generates the key in the\n  dashboard via \"Conexiones\" > \"Especializadas\" > \"Integración API\" card. \"La key se muestra una sola vez\" (shown\n  once; if lost a new one must be generated). Encuadrado states it does not store the key.\nscope_note: >-\n  The key cannot perform confidential actions; it only allows listing available\
  \ slots and creating bookings on the\n  holder's services, subject to the same validations as the public profile. Only services owned by the key holder\n  are accessible.\nfailure: 'Requests without a valid key receive 401 with {\"error\": \"UNAUTHORIZED\"} (OpenAPI info.description).'\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/encuadrado/authentication/encuadrado-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Healthcare
- Practice Management
- Scheduling
- Payments
- Invoicing
- Electronic Health Records
- Chile
- Mexico
---
