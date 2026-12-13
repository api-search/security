---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rebasedev-com-br-cat-logo-api-openapi.yml
  format: yaml
  label: Rebase Catálogo API
  slug: rebasedev-com-br-cat-logo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebasedev-com-br/openapi/rebasedev-com-br-cat-logo-api-openapi.yml
- filename: rebasedev-com-br-seus-dados-api-openapi.yml
  format: yaml
  label: Rebase Seus dados API
  slug: rebasedev-com-br-seus-dados-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebasedev-com-br/openapi/rebasedev-com-br-seus-dados-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Rebase Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rebase secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Rebase
provider_slug: rebasedev-com-br
scheme_count: 1
schemes:
- description: 'O token pessoal, gerado em `/jobs/perfil/agentes` (entrando com o LinkedIn). Começa com `rbj_`, não vence, e se revoga na mesma tela. Mande em `Authorization: Bearer <token>`.'
  name: token
  scheme: bearer
  sources:
  - openapi/rebasedev-com-br-openapi.yml
  type: http
slug: rebasedev-com-br-authentication
source_filename: rebasedev-com-br-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/rebasedev-com-br-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: token\n  type: http\n  scheme: bearer\n  description: 'O token pessoal, gerado em `/jobs/perfil/agentes` (entrando com o LinkedIn).\n    Começa com `rbj_`, não vence, e se revoga na mesma tela. Mande em `Authorization: Bearer\n    <token>`.'\n  sources:\n  - openapi/rebasedev-com-br-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/rebasedev-com-br/authentication/rebasedev-com-br-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Mentorship
- Remote Jobs
- Career Development
- Brazil
---
