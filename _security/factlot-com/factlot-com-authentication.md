---
anonymous_access: false
api_key_in: []
api_specs:
- filename: factlot-com-audit-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Audit API
  slug: factlot-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-audit-api-openapi.yml
- filename: factlot-com-calc-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Calc API
  slug: factlot-com-calc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-calc-api-openapi.yml
- filename: factlot-com-comps-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Comps API
  slug: factlot-com-comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-comps-api-openapi.yml
- filename: factlot-com-doc-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Doc API
  slug: factlot-com-doc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-doc-api-openapi.yml
- filename: factlot-com-estoppel-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Estoppel API
  slug: factlot-com-estoppel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-estoppel-api-openapi.yml
- filename: factlot-com-facts-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Facts API
  slug: factlot-com-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-facts-api-openapi.yml
- filename: factlot-com-id-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server ID API
  slug: factlot-com-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-id-api-openapi.yml
- filename: factlot-com-registry-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Registry API
  slug: factlot-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-registry-api-openapi.yml
- filename: factlot-com-rent-roll-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Rent Roll API
  slug: factlot-com-rent-roll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-rent-roll-api-openapi.yml
- filename: factlot-com-report-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Report API
  slug: factlot-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-report-api-openapi.yml
- filename: factlot-com-reports-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Reports API
  slug: factlot-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-reports-api-openapi.yml
- filename: factlot-com-rules-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Rules API
  slug: factlot-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-rules-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Authentication
name_suffix: Authentication
oauth_flows: []
overview: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server
provider_slug: factlot-com
scheme_count: 1
schemes:
- description: Only if the server sets FACTLOT_API_KEY.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/factlot-com-openapi.json
  type: http
slug: factlot-com-authentication
source_filename: factlot-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: derived\nsource: openapi/factlot-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Only if the server sets FACTLOT_API_KEY.\n  sources:\n  - openapi/factlot-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/factlot-com/authentication/factlot-com-authentication.yml
summary_line: http · 1 scheme
tags:
- RealEstate
- AI
- Data
- Commercial
- Houston
---
