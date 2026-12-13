---
anonymous_access: false
api_key_in: []
api_specs:
- filename: snabber-com-br-cart-o-de-cr-dito-api-openapi.yml
  format: yaml
  label: Snabber Cartão de crédito API
  slug: snabber-com-br-cart-o-de-cr-dito-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snabber-com-br/openapi/snabber-com-br-cart-o-de-cr-dito-api-openapi.yml
- filename: snabber-com-br-categorias-api-openapi.yml
  format: yaml
  label: Snabber Categorias API
  slug: snabber-com-br-categorias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snabber-com-br/openapi/snabber-com-br-categorias-api-openapi.yml
- filename: snabber-com-br-contas-api-openapi.yml
  format: yaml
  label: Snabber Contas API
  slug: snabber-com-br-contas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snabber-com-br/openapi/snabber-com-br-contas-api-openapi.yml
- filename: snabber-com-br-escrita-e-desfazer-api-openapi.yml
  format: yaml
  label: Snabber Escrita e desfazer API
  slug: snabber-com-br-escrita-e-desfazer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snabber-com-br/openapi/snabber-com-br-escrita-e-desfazer-api-openapi.yml
- filename: snabber-com-br-investimentos-api-openapi.yml
  format: yaml
  label: Snabber Investimentos API
  slug: snabber-com-br-investimentos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snabber-com-br/openapi/snabber-com-br-investimentos-api-openapi.yml
- filename: snabber-com-br-planejamento-api-openapi.yml
  format: yaml
  label: Snabber Planejamento API
  slug: snabber-com-br-planejamento-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snabber-com-br/openapi/snabber-com-br-planejamento-api-openapi.yml
- filename: snabber-com-br-transa-es-api-openapi.yml
  format: yaml
  label: Snabber Transações API
  slug: snabber-com-br-transa-es-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snabber-com-br/openapi/snabber-com-br-transa-es-api-openapi.yml
- filename: snabber-com-br-workspaces-api-openapi.yml
  format: yaml
  label: Snabber Workspaces API
  slug: snabber-com-br-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snabber-com-br/openapi/snabber-com-br-workspaces-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Snabber Authentication
name_suffix: Authentication
oauth_flows: []
overview: Snabber secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Snabber
provider_slug: snabber-com-br
scheme_count: 1
schemes:
- bearerFormat: snb_live_*
  description: 'Chave de API gerada em /integrations. Envie como `Authorization: Bearer snb_live_...`'
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/snabber-com-br-openapi.json
  type: http
slug: snabber-com-br-authentication
source_filename: snabber-com-br-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/snabber-com-br-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  bearerFormat: snb_live_*\n  description: 'Chave de API gerada em /integrations. Envie como `Authorization: Bearer snb_live_...`'\n  sources:\n  - openapi/snabber-com-br-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/snabber-com-br/authentication/snabber-com-br-authentication.yml
summary_line: http · 1 scheme
tags:
- Fintech
- Personal Finance
- Open Finance
- Artificial Intelligence
- Brazil
---
