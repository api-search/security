---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: prediohq-com-inmueble-api-openapi.yml
  format: yaml
  label: Predio Inmueble API
  slug: prediohq-com-inmueble-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prediohq-com/openapi/prediohq-com-inmueble-api-openapi.yml
- filename: prediohq-com-operaci-n-api-openapi.yml
  format: yaml
  label: Predio Operación API
  slug: prediohq-com-operaci-n-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prediohq-com/openapi/prediohq-com-operaci-n-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Predio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Predio secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Predio
provider_slug: prediohq-com
scheme_count: 1
schemes:
- description: API key del tenant (test/prod). Una key ausente o desconocida responde 401.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/prediohq-com-openapi.yaml
  type: apiKey
slug: prediohq-com-authentication
source_filename: prediohq-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/prediohq-com-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API key del tenant (test/prod). Una key ausente o desconocida responde 401.\n  sources:\n  - openapi/prediohq-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/prediohq-com/authentication/prediohq-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- PropTech
- Real Estate
- Data API
- Spanish Cadastre
- MCP
---
