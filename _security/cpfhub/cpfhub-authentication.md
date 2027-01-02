---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: cpfhub-assinatura-eletronica-api-openapi.yml
  format: yaml
  label: CPFHub Assinatura Eletrônica API
  slug: cpfhub-assinatura-eletronica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-assinatura-eletronica-api-openapi.yml
- filename: cpfhub-cnpj-api-openapi.yml
  format: yaml
  label: CPFHub CNPJ API
  slug: cpfhub-cnpj-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-cnpj-api-openapi.yml
- filename: cpfhub-consulta-em-lote-api-openapi.yml
  format: yaml
  label: CPFHub Consulta em Lote API
  slug: cpfhub-consulta-em-lote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-consulta-em-lote-api-openapi.yml
- filename: cpfhub-consulta-em-tempo-real-api-openapi.yml
  format: yaml
  label: CPFHub Consulta em Tempo Real API
  slug: cpfhub-consulta-em-tempo-real-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-consulta-em-tempo-real-api-openapi.yml
- filename: cpfhub-cpf-api-openapi.yml
  format: yaml
  label: CPFHub CPF API
  slug: cpfhub-cpf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-cpf-api-openapi.yml
- filename: cpfhub-quota-api-openapi.yml
  format: yaml
  label: CPFHub Quota API
  slug: cpfhub-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-quota-api-openapi.yml
- filename: cpfhub-verificacao-de-identidade-api-openapi.yml
  format: yaml
  label: CPFHub Verificação de Identidade API
  slug: cpfhub-verificacao-de-identidade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-verificacao-de-identidade-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CPFHub Authentication
name_suffix: Authentication
oauth_flows: []
overview: CPFHub secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: CPFHub
provider_slug: cpfhub
scheme_count: 1
schemes:
- description: 'Gere sua API Key em https://app.cpfhub.io.

    Envie em todas as requisições: `x-api-key: sua-api-key`'
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/cpfhub-openapi.yml
  type: apiKey
slug: cpfhub-authentication
source_filename: cpfhub-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/cpfhub-openapi.yml\n- https://www.cpfhub.io/documentacao/referencia.md\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'Gere sua API Key em https://app.cpfhub.io.\n\n    Envie em todas as requisições: `x-api-key: sua-api-key`'\n  sources:\n  - openapi/cpfhub-openapi.yml\ndocs: https://www.cpfhub.io/documentacao/referencia\nnotes: 'Create the key at https://app.cpfhub.io/api-keys and keep it on a server. There is no Authorization: Bearer scheme. The MCP server uses\n  the same key and header. Batches and verification links can be read only with the key that created them.'\n"
source_yaml_url: https://artifacts.apis.io/cpfhub/authentication/cpfhub-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Identity Verification
- CPF
- CNPJ
- Brazil
- KYC
- Fraud Prevention
- E-Signature
- Age Verification
- DATA LOOKUP
- MCP
- Public APIs
---
