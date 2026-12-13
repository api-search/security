---
anonymous_access: false
api_key_in: []
api_specs:
- filename: timbrix-mx-api-keys-api-openapi.yml
  format: yaml
  label: Timbrix API Keys API
  slug: timbrix-mx-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-api-keys-api-openapi.yml
- filename: timbrix-mx-audit-logs-api-openapi.yml
  format: yaml
  label: Timbrix Audit Logs API
  slug: timbrix-mx-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-audit-logs-api-openapi.yml
- filename: timbrix-mx-auth-api-openapi.yml
  format: yaml
  label: Timbrix Auth API
  slug: timbrix-mx-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-auth-api-openapi.yml
- filename: timbrix-mx-customers-api-openapi.yml
  format: yaml
  label: Timbrix Customers API
  slug: timbrix-mx-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-customers-api-openapi.yml
- filename: timbrix-mx-invoices-api-openapi.yml
  format: yaml
  label: Timbrix Invoices API
  slug: timbrix-mx-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-invoices-api-openapi.yml
- filename: timbrix-mx-monitoring-api-openapi.yml
  format: yaml
  label: Timbrix Monitoring API
  slug: timbrix-mx-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-monitoring-api-openapi.yml
- filename: timbrix-mx-oauth-api-openapi.yml
  format: yaml
  label: Timbrix OAuth API
  slug: timbrix-mx-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-oauth-api-openapi.yml
- filename: timbrix-mx-organizations-api-openapi.yml
  format: yaml
  label: Timbrix Organizations API
  slug: timbrix-mx-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-organizations-api-openapi.yml
- filename: timbrix-mx-partners-admin-api-openapi.yml
  format: yaml
  label: Timbrix Partners Admin API
  slug: timbrix-mx-partners-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-partners-admin-api-openapi.yml
- filename: timbrix-mx-partners-api-openapi.yml
  format: yaml
  label: Timbrix Partners API
  slug: timbrix-mx-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-partners-api-openapi.yml
- filename: timbrix-mx-products-api-openapi.yml
  format: yaml
  label: Timbrix Products API
  slug: timbrix-mx-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-products-api-openapi.yml
- filename: timbrix-mx-request-logs-api-openapi.yml
  format: yaml
  label: Timbrix Request Logs API
  slug: timbrix-mx-request-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-request-logs-api-openapi.yml
- filename: timbrix-mx-sat-api-openapi.yml
  format: yaml
  label: Timbrix Sat API
  slug: timbrix-mx-sat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-sat-api-openapi.yml
- filename: timbrix-mx-series-api-openapi.yml
  format: yaml
  label: Timbrix Series API
  slug: timbrix-mx-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-series-api-openapi.yml
- filename: timbrix-mx-users-api-openapi.yml
  format: yaml
  label: Timbrix Users API
  slug: timbrix-mx-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-users-api-openapi.yml
- filename: timbrix-mx-webhooks-api-openapi.yml
  format: yaml
  label: Timbrix Webhooks API
  slug: timbrix-mx-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timbrix-mx/openapi/timbrix-mx-webhooks-api-openapi.yml
auth_types: []
description: Client authenticates using an HTTP Bearer token (JWT) passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Timbrix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Timbrix declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Timbrix
provider_slug: timbrix-mx
scheme_count: 1
schemes:
- evidence: '-H "Authorization: Bearer <token>"'
  header: Authorization
  location: header
  name: bearer
  type: http-bearer
slug: timbrix-mx-authentication
source_filename: timbrix-mx-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.timbrix.mx/api-reference/oauth/create-app.md
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.timbrix.mx/api-reference/oauth/create-app.md\nsources:\n- https://docs.timbrix.mx/api-reference/oauth/create-app.md\n- https://docs.timbrix.mx/api-reference/oauth/list-apps.md\n- https://docs.timbrix.mx/api-reference/oauth/get-app.md\n- https://docs.timbrix.mx/api-reference/oauth/update-app.md\ndescription: Client authenticates using an HTTP Bearer token (JWT) passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: bearer\n  evidence: '-H \"Authorization: Bearer <token>\"'\n  location: header\n  header: Authorization\ndocs: https://docs.timbrix.mx/api-reference/oauth/create-app.md\n"
source_yaml_url: https://artifacts.apis.io/timbrix-mx/authentication/timbrix-mx-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Invoicing
- CFDI
- Mexico
---
