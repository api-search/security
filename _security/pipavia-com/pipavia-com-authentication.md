---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pipavia-com-account-api-openapi.yml
  format: yaml
  label: Pipavia Account API
  slug: pipavia-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-account-api-openapi.yml
- filename: pipavia-com-admin-api-openapi.yml
  format: yaml
  label: Pipavia Admin API
  slug: pipavia-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-admin-api-openapi.yml
- filename: pipavia-com-audit-api-openapi.yml
  format: yaml
  label: Pipavia Audit API
  slug: pipavia-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-audit-api-openapi.yml
- filename: pipavia-com-billing-api-openapi.yml
  format: yaml
  label: Pipavia Billing API
  slug: pipavia-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-billing-api-openapi.yml
- filename: pipavia-com-byok-api-openapi.yml
  format: yaml
  label: Pipavia Byok API
  slug: pipavia-com-byok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-byok-api-openapi.yml
- filename: pipavia-com-catalog-api-openapi.yml
  format: yaml
  label: Pipavia Catalog API
  slug: pipavia-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-catalog-api-openapi.yml
- filename: pipavia-com-credits-api-openapi.yml
  format: yaml
  label: Pipavia Credits API
  slug: pipavia-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-credits-api-openapi.yml
- filename: pipavia-com-discovery-api-openapi.yml
  format: yaml
  label: Pipavia Discovery API
  slug: pipavia-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-discovery-api-openapi.yml
- filename: pipavia-com-endpoints-api-openapi.yml
  format: yaml
  label: Pipavia Endpoints API
  slug: pipavia-com-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-endpoints-api-openapi.yml
- filename: pipavia-com-human-api-openapi.yml
  format: yaml
  label: Pipavia Human API
  slug: pipavia-com-human-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-human-api-openapi.yml
- filename: pipavia-com-keys-api-openapi.yml
  format: yaml
  label: Pipavia Keys API
  slug: pipavia-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-keys-api-openapi.yml
- filename: pipavia-com-mcp-api-openapi.yml
  format: yaml
  label: Pipavia MCP API
  slug: pipavia-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-mcp-api-openapi.yml
- filename: pipavia-com-meta-api-openapi.yml
  format: yaml
  label: Pipavia Meta API
  slug: pipavia-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-meta-api-openapi.yml
- filename: pipavia-com-routing-api-openapi.yml
  format: yaml
  label: Pipavia Routing API
  slug: pipavia-com-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipavia-com/openapi/pipavia-com-routing-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Pipavia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pipavia secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pipavia
provider_slug: pipavia-com
scheme_count: 1
schemes:
- description: A Conduit key (trial_… self-serve, or a registered key). Admin routes take the admin secret instead.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/router-pipavia-openapi.json
  type: http
slug: pipavia-com-authentication
source_filename: pipavia-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/router-pipavia-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A Conduit key (trial_… self-serve, or a registered key). Admin routes take the\n    admin secret instead.\n  sources:\n  - openapi/router-pipavia-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pipavia-com/authentication/pipavia-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Marketplace
- Data
- MCP
- Connectors
---
