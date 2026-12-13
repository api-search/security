---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: tedix-dev-app-adapters-api-openapi.yml
  format: yaml
  label: Tedix App Adapters API
  slug: tedix-dev-app-adapters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-app-adapters-api-openapi.yml
- filename: tedix-dev-app-tools-api-openapi.yml
  format: yaml
  label: Tedix App Tools API
  slug: tedix-dev-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-app-tools-api-openapi.yml
- filename: tedix-dev-apps-api-openapi.yml
  format: yaml
  label: Tedix Apps API
  slug: tedix-dev-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-apps-api-openapi.yml
- filename: tedix-dev-audit-api-openapi.yml
  format: yaml
  label: Tedix Audit API
  slug: tedix-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-audit-api-openapi.yml
- filename: tedix-dev-billing-api-openapi.yml
  format: yaml
  label: Tedix Billing API
  slug: tedix-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-billing-api-openapi.yml
- filename: tedix-dev-catalog-api-openapi.yml
  format: yaml
  label: Tedix Catalog API
  slug: tedix-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-catalog-api-openapi.yml
- filename: tedix-dev-members-api-openapi.yml
  format: yaml
  label: Tedix Members API
  slug: tedix-dev-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-members-api-openapi.yml
- filename: tedix-dev-org-usage-api-openapi.yml
  format: yaml
  label: Tedix Org Usage API
  slug: tedix-dev-org-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-org-usage-api-openapi.yml
- filename: tedix-dev-organizations-api-openapi.yml
  format: yaml
  label: Tedix Organizations API
  slug: tedix-dev-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-organizations-api-openapi.yml
- filename: tedix-dev-tedi-app-assignments-api-openapi.yml
  format: yaml
  label: Tedix Tedi App Assignments API
  slug: tedix-dev-tedi-app-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-tedi-app-assignments-api-openapi.yml
- filename: tedix-dev-tedi-usage-api-openapi.yml
  format: yaml
  label: Tedix Tedi Usage API
  slug: tedix-dev-tedi-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-tedi-usage-api-openapi.yml
- filename: tedix-dev-tedis-api-openapi.yml
  format: yaml
  label: Tedix Tedis API
  slug: tedix-dev-tedis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-tedis-api-openapi.yml
- filename: tedix-dev-templates-api-openapi.yml
  format: yaml
  label: Tedix Templates API
  slug: tedix-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-templates-api-openapi.yml
- filename: tedix-dev-tenant-catalog-api-openapi.yml
  format: yaml
  label: Tedix Tenant Catalog API
  slug: tedix-dev-tenant-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-tenant-catalog-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Tedix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tedix secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Tedix
provider_slug: tedix-dev
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: Descope JWT token (user or M2M)
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/tedix-dev-openapi.json
  type: http
- description: Organization-scoped API key (sk_ prefix)
  in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/tedix-dev-openapi.json
  type: apiKey
slug: tedix-dev-authentication
source_filename: tedix-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/tedix-dev-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Descope JWT token (user or M2M)\n  sources:\n  - openapi/tedix-dev-openapi.json\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Organization-scoped API key (sk_ prefix)\n  sources:\n  - openapi/tedix-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tedix-dev/authentication/tedix-dev-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Artificial Intelligence
- Enterprise
- Infrastructure
- Collaboration
- Data Governance
---
