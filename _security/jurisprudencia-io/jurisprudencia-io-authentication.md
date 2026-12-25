---
anonymous_access: false
api_key_in: []
api_specs:
- filename: jurisprudencia-io-administrative-documents-api-openapi.yml
  format: yaml
  label: Jurisprudencia.io Administrative Documents API
  slug: jurisprudencia-io-administrative-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisprudencia-io/openapi/jurisprudencia-io-administrative-documents-api-openapi.yml
- filename: jurisprudencia-io-case-law-api-openapi.yml
  format: yaml
  label: Jurisprudencia.io Case law API
  slug: jurisprudencia-io-case-law-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisprudencia-io/openapi/jurisprudencia-io-case-law-api-openapi.yml
- filename: jurisprudencia-io-decisions-api-openapi.yml
  format: yaml
  label: Jurisprudencia.io Decisions API
  slug: jurisprudencia-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisprudencia-io/openapi/jurisprudencia-io-decisions-api-openapi.yml
- filename: jurisprudencia-io-evidence-api-openapi.yml
  format: yaml
  label: Jurisprudencia.io Evidence API
  slug: jurisprudencia-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisprudencia-io/openapi/jurisprudencia-io-evidence-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Jurisprudencia.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Jurisprudencia.io secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Jurisprudencia.io
provider_slug: jurisprudencia-io
scheme_count: 1
schemes:
- credential: API key generated in the account dashboard after login (Claves de API)
  format: 'Authorization: Bearer TU_CLAVE_API'
  header: Authorization
  in: header
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/jurisprudencia-io-openapi.yml
  - https://jurisprudencia.io/api/
  type: http
slug: jurisprudencia-io-authentication
source_filename: jurisprudencia-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://jurisprudencia.io/api/\ndocs: https://jurisprudencia.io/api/\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer TU_CLAVE_API'\n  credential: API key generated in the account dashboard after login (Claves de API)\n  sources:\n  - openapi/jurisprudencia-io-openapi.yml\n  - https://jurisprudencia.io/api/\nnotes:\n- '\"Incluye una clave de API en la cabecera Authorization de cada solicitud. La documentación es pública; las consultas requieren un token válido y los permisos correspondientes.\"'\n- All keys on an account share the account's query balance.\n- Docs warn not to publish the key in the browser, repositories or shared documents.\n- No OAuth scopes are documented for the REST API; 401/403 mean invalid token or insufficient permissions.\n"
source_yaml_url: https://artifacts.apis.io/jurisprudencia-io/authentication/jurisprudencia-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Legal
- Case Law
- Legal Research
- Spain
- European Union
- Artificial Intelligence
- MCP
---
