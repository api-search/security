---
anonymous_access: false
api_key_in: []
api_specs:
- filename: panadata-catalog-api-openapi.yml
  format: yaml
  label: Panadata Catalog API
  slug: panadata-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-catalog-api-openapi.yml
- filename: panadata-context-api-openapi.yml
  format: yaml
  label: Panadata Context API
  slug: panadata-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-context-api-openapi.yml
- filename: panadata-documents-api-openapi.yml
  format: yaml
  label: Panadata Documents API
  slug: panadata-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-documents-api-openapi.yml
- filename: panadata-downloads-api-openapi.yml
  format: yaml
  label: Panadata Downloads API
  slug: panadata-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-downloads-api-openapi.yml
- filename: panadata-entities-api-openapi.yml
  format: yaml
  label: Panadata Entities API
  slug: panadata-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-entities-api-openapi.yml
- filename: panadata-estimates-api-openapi.yml
  format: yaml
  label: Panadata Estimates API
  slug: panadata-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-estimates-api-openapi.yml
- filename: panadata-gov-entities-api-openapi.yml
  format: yaml
  label: Panadata Gov Entities API
  slug: panadata-gov-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-gov-entities-api-openapi.yml
- filename: panadata-missing-records-api-openapi.yml
  format: yaml
  label: Panadata Missing Records API
  slug: panadata-missing-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-missing-records-api-openapi.yml
- filename: panadata-resolve-api-openapi.yml
  format: yaml
  label: Panadata Resolve API
  slug: panadata-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-resolve-api-openapi.yml
- filename: panadata-search-api-openapi.yml
  format: yaml
  label: Panadata Search API
  slug: panadata-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-search-api-openapi.yml
- filename: panadata-update-requests-api-openapi.yml
  format: yaml
  label: Panadata Update Requests API
  slug: panadata-update-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-update-requests-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Panadata Authentication
name_suffix: Authentication
oauth_flows: []
overview: Panadata secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Panadata
provider_slug: panadata
scheme_count: 1
schemes:
- description: 'Authorization: Bearer pk_...'
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/panadata-openapi.yml
  type: http
slug: panadata-authentication
source_filename: panadata-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://platform.panadata.net/docs/guias/autenticacion ; openapi/panadata-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer pk_...'\n  sources:\n  - openapi/panadata-openapi.yml\ndocs: https://platform.panadata.net/docs/guias/autenticacion\nkey_format:\n  live: pk_\n  test: pk_test_\nkey_management: Keys are created on the dashboard API Keys page; the full key is shown\n  once. A free key lasts 90 days without a purchase; any purchase makes it permanent.\nunauthenticated_routes:\n- GET /health\n- POST /v5/resolve (one row, level-0 tier)\n- GET /v5/entities/{id} (level-0 tier)\nmcp:\n  api_key_header: 'X-Api-Key (or Authorization: Bearer)'\n  oauth: claude.ai / ChatGPT / Gemini connect by OAuth (sign in with Panadata); authorization\n    server https://mcp.panadata.net/ with dynamic client registration\n"
source_yaml_url: https://artifacts.apis.io/panadata/authentication/panadata-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Public Records
- KYC
- KYB
- AML
- Due Diligence
- Compliance
- Sanctions Screening
- Corporate Registry
- Panama
- MCP
---
