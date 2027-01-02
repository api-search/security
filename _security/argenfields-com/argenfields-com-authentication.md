---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: argenfields-com-emergencias-api-openapi.yml
  format: yaml
  label: ArgenFields Emergencias API
  slug: argenfields-com-emergencias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-emergencias-api-openapi.yml
- filename: argenfields-com-eudr-api-openapi.yml
  format: yaml
  label: ArgenFields Eudr API
  slug: argenfields-com-eudr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-eudr-api-openapi.yml
- filename: argenfields-com-eventos-api-openapi.yml
  format: yaml
  label: ArgenFields Eventos API
  slug: argenfields-com-eventos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-eventos-api-openapi.yml
- filename: argenfields-com-historia-api-openapi.yml
  format: yaml
  label: ArgenFields Historia API
  slug: argenfields-com-historia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-historia-api-openapi.yml
- filename: argenfields-com-normas-api-openapi.yml
  format: yaml
  label: ArgenFields Normas API
  slug: argenfields-com-normas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-normas-api-openapi.yml
- filename: argenfields-com-noticias-api-openapi.yml
  format: yaml
  label: ArgenFields Noticias API
  slug: argenfields-com-noticias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-noticias-api-openapi.yml
- filename: argenfields-com-precios-api-openapi.yml
  format: yaml
  label: ArgenFields Precios API
  slug: argenfields-com-precios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-precios-api-openapi.yml
- filename: argenfields-com-suelo-api-openapi.yml
  format: yaml
  label: ArgenFields Suelo API
  slug: argenfields-com-suelo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-suelo-api-openapi.yml
- filename: argenfields-com-tierra-api-openapi.yml
  format: yaml
  label: ArgenFields Tierra API
  slug: argenfields-com-tierra-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-tierra-api-openapi.yml
- filename: argenfields-com-valor-api-openapi.yml
  format: yaml
  label: ArgenFields Valor API
  slug: argenfields-com-valor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-valor-api-openapi.yml
- filename: argenfields-com-zona-api-openapi.yml
  format: yaml
  label: ArgenFields Zona API
  slug: argenfields-com-zona-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-zona-api-openapi.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ArgenFields Authentication
name_suffix: Authentication
oauth_flows: []
overview: ArgenFields secures its APIs with http and apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ArgenFields
provider_slug: argenfields-com
scheme_count: 2
schemes:
- description: 'Authorization: Bearer af_… — the primary way to send the key.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/argenfields-com-openapi.yml
  - https://www.argenfields.com/en/desarrolladores/docs/autenticacion
  type: http
- description: Alternative header for clients that cannot modify Authorization. The docs say keys must never go in the URL.
  in: header
  name: apiKey
  parameter: X-Api-Key
  sources:
  - openapi/argenfields-com-openapi.yml
  - https://www.argenfields.com/en/desarrolladores/docs/autenticacion
  type: apiKey
slug: argenfields-com-authentication
source_filename: argenfields-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.argenfields.com/en/desarrolladores/docs/autenticacion\ndocs: https://www.argenfields.com/en/desarrolladores/docs/autenticacion\nsummary:\n  types: [http, apiKey]\n  api_key_in: [header]\n  key_prefix: af_\n  key_length: 35\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer af_… — the primary way to send the key.'\n  sources: [openapi/argenfields-com-openapi.yml, https://www.argenfields.com/en/desarrolladores/docs/autenticacion]\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Alternative header for clients that cannot modify Authorization. The docs say keys must never go in the URL.\n  sources: [openapi/argenfields-com-openapi.yml, https://www.argenfields.com/en/desarrolladores/docs/autenticacion]\nkey_management:\n  issuance: Keys are created in the account dashboard and shown only once; ArgenFields stores only a fingerprint.\n \
  \ permissions: Each key carries its own permissions (suelo, valor, historia, eudr); a key without permission for a request gets 403 forbidden. Data-by-country endpoints (precios, tierra, zona, emergencias) need no permission.\n  rotation: Rotating creates a new key with the same settings and the old one stops working immediately; revoking turns it off.\n  keys_per_plan: {Plus: 2, Pro: 10}\n  plan_required: Keys only work for accounts on Plus or Pro (otherwise 403 plan_required).\ncors: The API accepts requests from any origin (CORS); the docs advise calling it from a server so the key is not exposed in page code.\nmcp:\n  endpoint: https://www.argenfields.com/api/mcp\n  methods: [OAuth (custom connector in Claude / ChatGPT), 'API key in Authorization: Bearer']\n  note: Per the MCP docs, without a credential the server answers 401 with the address of its OAuth metadata.\n  docs: https://www.argenfields.com/en/desarrolladores/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/argenfields-com/authentication/argenfields-com-authentication.yml
summary_line: http/apiKey · 2 schemes
tags:
- Company
- Agriculture
- Farmland
- Geospatial
- Soil Data
- Land Valuation
- EUDR
- Commodity Prices
- Latin America
- MCP
---
