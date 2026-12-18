---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: datlo-adminbigquery-api-openapi.yml
  format: yaml
  label: Datlo Admin Big Query API
  slug: datlo-adminbigquery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datlo/openapi/datlo-adminbigquery-api-openapi.yml
- filename: datlo-admindatasets-api-openapi.yml
  format: yaml
  label: Datlo Admin Datasets API
  slug: datlo-admindatasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datlo/openapi/datlo-admindatasets-api-openapi.yml
- filename: datlo-adminendpoints-api-openapi.yml
  format: yaml
  label: Datlo Admin Endpoints API
  slug: datlo-adminendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datlo/openapi/datlo-adminendpoints-api-openapi.yml
- filename: datlo-datlo-apicultor-api-api-openapi.yml
  format: yaml
  label: Datlo Datlo.Apicultor.Api API
  slug: datlo-datlo-apicultor-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datlo/openapi/datlo-datlo-apicultor-api-api-openapi.yml
- filename: datlo-empresas-brasil-api-openapi.yml
  format: yaml
  label: Datlo Empresas Brasil API
  slug: datlo-empresas-brasil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datlo/openapi/datlo-empresas-brasil-api-openapi.yml
- filename: datlo-empresas-situacao-cadastral-api-api-openapi.yml
  format: yaml
  label: Datlo Empresas Situacao Cadastral API
  slug: datlo-empresas-situacao-cadastral-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datlo/openapi/datlo-empresas-situacao-cadastral-api-api-openapi.yml
- filename: datlo-data-query-api-openapi.yml
  format: yaml
  label: Datlo Data Query API
  slug: datlo-data-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datlo/openapi/datlo-data-query-api-openapi.yml
- filename: datlo-open-api-api-openapi.yml
  format: yaml
  label: Datlo Open API
  slug: datlo-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datlo/openapi/datlo-open-api-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Datlo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Datlo secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Datlo
provider_slug: datlo
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: 'JWT: Bearer {token}'
  name: Bearer
  scheme: bearer
  sources:
  - openapi/datlo-apicultor-admin-openapi.yml
  - openapi/datlo-openapi.yml
  type: http
- description: API key para autenticação.
  in: header
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/datlo-openapi.yml
  type: apiKey
slug: datlo-authentication
source_filename: datlo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: openapi/datlo-apicultor-admin-openapi.yml, openapi/datlo-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: Bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'JWT: Bearer {token}'\n  sources:\n  - openapi/datlo-apicultor-admin-openapi.yml\n  - openapi/datlo-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: API key para autenticação.\n  sources:\n  - openapi/datlo-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/datlo/authentication/datlo-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Market Intelligence
- Geolocation
- Geomarketing
- Go-To-Market
- Data
- Artificial Intelligence
- Brazil
---
