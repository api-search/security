---
anonymous_access: false
api_key_in: []
api_specs:
- filename: voltplan-app-account-api-openapi.yml
  format: yaml
  label: VoltPlan Account API
  slug: voltplan-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-account-api-openapi.yml
- filename: voltplan-app-admin-affiliate-api-openapi.yml
  format: yaml
  label: VoltPlan Admin Affiliate API
  slug: voltplan-app-admin-affiliate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-admin-affiliate-api-openapi.yml
- filename: voltplan-app-admin-catalog-tools-api-openapi.yml
  format: yaml
  label: VoltPlan Admin Catalog Tools API
  slug: voltplan-app-admin-catalog-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-admin-catalog-tools-api-openapi.yml
- filename: voltplan-app-admin-components-api-openapi.yml
  format: yaml
  label: VoltPlan Admin Components API
  slug: voltplan-app-admin-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-admin-components-api-openapi.yml
- filename: voltplan-app-catalog-api-openapi.yml
  format: yaml
  label: VoltPlan Catalog API
  slug: voltplan-app-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-catalog-api-openapi.yml
- filename: voltplan-app-generators-api-openapi.yml
  format: yaml
  label: VoltPlan Generators API
  slug: voltplan-app-generators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-generators-api-openapi.yml
- filename: voltplan-app-mcp-api-openapi.yml
  format: yaml
  label: VoltPlan MCP API
  slug: voltplan-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-mcp-api-openapi.yml
- filename: voltplan-app-ops-api-openapi.yml
  format: yaml
  label: VoltPlan Ops API
  slug: voltplan-app-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-ops-api-openapi.yml
- filename: voltplan-app-redirects-api-openapi.yml
  format: yaml
  label: VoltPlan Redirects API
  slug: voltplan-app-redirects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-redirects-api-openapi.yml
- filename: voltplan-app-sharing-api-openapi.yml
  format: yaml
  label: VoltPlan Sharing API
  slug: voltplan-app-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-sharing-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: VoltPlan Authentication
name_suffix: Authentication
oauth_flows: []
overview: VoltPlan secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: VoltPlan
provider_slug: voltplan-app
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: 'PocketBase `users` auth token sent as `Authorization: Bearer <token>`. The server validates it per request with a PocketBase `authRefresh` call.'
  name: userBearer
  scheme: bearer
  sources:
  - openapi/voltplan-app-openapi.json
  type: http
slug: voltplan-app-authentication
source_filename: voltplan-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/voltplan-app-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: userBearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'PocketBase `users` auth token sent as `Authorization: Bearer <token>`. The server\n    validates it per request with a PocketBase `authRefresh` call.'\n  sources:\n  - openapi/voltplan-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/voltplan-app/authentication/voltplan-app-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Electrical
- RV
- Boat
- Off-Grid
- Wiring
---
