---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: obm-com-br-a-es-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Ações API
  slug: obm-com-br-a-es-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-a-es-api-openapi.yml
- filename: obm-com-br-bdrs-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market BDRs API
  slug: obm-com-br-bdrs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-bdrs-api-openapi.yml
- filename: obm-com-br-busca-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Busca API
  slug: obm-com-br-busca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-busca-api-openapi.yml
- filename: obm-com-br-conta-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Conta API
  slug: obm-com-br-conta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-conta-api-openapi.yml
- filename: obm-com-br-etfs-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market ETFs API
  slug: obm-com-br-etfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-etfs-api-openapi.yml
- filename: obm-com-br-fiis-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market FIIs API
  slug: obm-com-br-fiis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-fiis-api-openapi.yml
- filename: obm-com-br-fontes-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Fontes API
  slug: obm-com-br-fontes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-fontes-api-openapi.yml
- filename: obm-com-br-fundos-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Fundos API
  slug: obm-com-br-fundos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-fundos-api-openapi.yml
- filename: obm-com-br-ndices-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Índices API
  slug: obm-com-br-ndices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-ndices-api-openapi.yml
- filename: obm-com-br-renda-fixa-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Renda fixa API
  slug: obm-com-br-renda-fixa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-renda-fixa-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: OBM - Open Brazil Market Authentication
name_suffix: Authentication
oauth_flows: []
overview: OBM - Open Brazil Market secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: OBM - Open Brazil Market
provider_slug: obm-com-br
scheme_count: 2
schemes:
- name: PublicBearer
  scheme: bearer
  sources:
  - openapi/obm-com-br-openapi.yml
  type: http
- in: header
  name: PublicAPIKey
  parameter: X-API-Key
  sources:
  - openapi/obm-com-br-openapi.yml
  type: apiKey
slug: obm-com-br-authentication
source_filename: obm-com-br-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/obm-com-br-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: PublicBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/obm-com-br-openapi.yml\n- name: PublicAPIKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/obm-com-br-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/obm-com-br/authentication/obm-com-br-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Finance
- Data
- Brazil
---
