---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: vendizap-com-categorias-api-openapi.yml
  format: yaml
  label: Vendizap Categorias API
  slug: vendizap-com-categorias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-categorias-api-openapi.yml
- filename: vendizap-com-descontos-progressivos-api-openapi.yml
  format: yaml
  label: Vendizap Descontos Progressivos API
  slug: vendizap-com-descontos-progressivos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-descontos-progressivos-api-openapi.yml
- filename: vendizap-com-estoque-api-openapi.yml
  format: yaml
  label: Vendizap Estoque API
  slug: vendizap-com-estoque-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-estoque-api-openapi.yml
- filename: vendizap-com-pedidos-api-openapi.yml
  format: yaml
  label: Vendizap Pedidos API
  slug: vendizap-com-pedidos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-pedidos-api-openapi.yml
- filename: vendizap-com-produto-combinacoes-api-openapi.yml
  format: yaml
  label: Vendizap Produto Combinações API
  slug: vendizap-com-produto-combinacoes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-produto-combinacoes-api-openapi.yml
- filename: vendizap-com-produto-variacoes-api-openapi.yml
  format: yaml
  label: Vendizap Produto Variações API
  slug: vendizap-com-produto-variacoes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-produto-variacoes-api-openapi.yml
- filename: vendizap-com-produto-variaveis-api-openapi.yml
  format: yaml
  label: Vendizap Produto Variáveis API
  slug: vendizap-com-produto-variaveis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-produto-variaveis-api-openapi.yml
- filename: vendizap-com-produtos-api-openapi.yml
  format: yaml
  label: Vendizap Produtos API
  slug: vendizap-com-produtos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-produtos-api-openapi.yml
- filename: vendizap-com-usuario-api-openapi.yml
  format: yaml
  label: Vendizap Usuário API
  slug: vendizap-com-usuario-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-usuario-api-openapi.yml
- filename: vendizap-com-variacoes-api-openapi.yml
  format: yaml
  label: Vendizap Variações API
  slug: vendizap-com-variacoes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-variacoes-api-openapi.yml
- filename: vendizap-com-variaveis-api-openapi.yml
  format: yaml
  label: Vendizap Variáveis API
  slug: vendizap-com-variaveis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-variaveis-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Vendizap Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vendizap secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Vendizap
provider_slug: vendizap-com
scheme_count: 2
schemes:
- description: ID da integração fornecido no submenu Integrações da plataforma Vendizap.
  in: header
  name: AuthId
  parameter: X-Auth-Id
  sources:
  - openapi/vendizap-com-openapi.yaml
  type: apiKey
- description: Secret da integração fornecido no submenu Integrações da plataforma Vendizap.
  in: header
  name: AuthSecret
  parameter: X-Auth-Secret
  sources:
  - openapi/vendizap-com-openapi.yaml
  type: apiKey
slug: vendizap-com-authentication
source_filename: vendizap-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vendizap-com-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: AuthId\n  type: apiKey\n  in: header\n  parameter: X-Auth-Id\n  description: ID da integração fornecido no submenu Integrações da plataforma Vendizap.\n  sources:\n  - openapi/vendizap-com-openapi.yaml\n- name: AuthSecret\n  type: apiKey\n  in: header\n  parameter: X-Auth-Secret\n  description: Secret da integração fornecido no submenu Integrações da plataforma Vendizap.\n  sources:\n  - openapi/vendizap-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/vendizap-com/authentication/vendizap-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- E-Commerce
- WhatsApp commerce
- digital catalog
---
