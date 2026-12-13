---
anonymous_access: false
api_key_in: []
api_specs:
- filename: doola-annual-report-filing-api-openapi.yml
  format: yaml
  label: Doola Annual Report Filing API
  slug: doola-annual-report-filing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-annual-report-filing-api-openapi.yml
- filename: doola-companies-api-openapi.yml
  format: yaml
  label: Doola Companies API
  slug: doola-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-companies-api-openapi.yml
- filename: doola-compliance-api-openapi.yml
  format: yaml
  label: Doola Compliance API
  slug: doola-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-compliance-api-openapi.yml
- filename: doola-customer-sessions-api-openapi.yml
  format: yaml
  label: Doola Customer sessions API
  slug: doola-customer-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-customer-sessions-api-openapi.yml
- filename: doola-customers-api-openapi.yml
  format: yaml
  label: Doola Customers API
  slug: doola-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-customers-api-openapi.yml
- filename: doola-documents-api-openapi.yml
  format: yaml
  label: Doola Documents API
  slug: doola-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-documents-api-openapi.yml
- filename: doola-itin-api-openapi.yml
  format: yaml
  label: Doola ITIN API
  slug: doola-itin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-itin-api-openapi.yml
- filename: doola-playground-sandbox-only-api-openapi.yml
  format: yaml
  label: Doola Playground (sandbox only) API
  slug: doola-playground-sandbox-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-playground-sandbox-only-api-openapi.yml
- filename: doola-reference-data-api-openapi.yml
  format: yaml
  label: Doola Reference data API
  slug: doola-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-reference-data-api-openapi.yml
- filename: doola-required-actions-api-openapi.yml
  format: yaml
  label: Doola Required Actions API
  slug: doola-required-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-required-actions-api-openapi.yml
- filename: doola-sdk-api-openapi.yml
  format: yaml
  label: Doola SDK API
  slug: doola-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-sdk-api-openapi.yml
- filename: doola-signatures-api-openapi.yml
  format: yaml
  label: Doola Signatures API
  slug: doola-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-signatures-api-openapi.yml
- filename: doola-tax-filing-api-openapi.yml
  format: yaml
  label: Doola Tax Filing API
  slug: doola-tax-filing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-tax-filing-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Doola Authentication
name_suffix: Authentication
oauth_flows: []
overview: Doola declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Doola
provider_slug: doola
scheme_count: 2
schemes:
- evidence: Every request is authenticated with an API key sent in the `Authorization` header.
  header: Authorization
  how_to_obtain: The doola team issues your first API key for each environment. After that, signed-in Partner Portal users create, revoke and delete keys themselves.
  location: header
  name: API Key
  type: apiKey
- authorize_url: /oauth2/authorize
  evidence: 'Every request except the public `/.well-known/*` discovery documents must carry an `Authorization: Bearer <token>` header.'
  header: Authorization
  how_to_obtain: Clients follow the discovery documents and OAuth endpoints to obtain a bearer token via supported grants (authorization_code, client_credentials, refresh_token).
  location: header
  name: MCP OAuth
  token_url: /oauth2/token
  type: oauth2
slug: doola-authentication
source_filename: doola-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.doola.com/api/authentication.md
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.doola.com/api/authentication.md\nsources:\n- https://docs.doola.com/api/authentication.md\n- https://docs.doola.com/mcp/authentication.md\n- https://docs.doola.com/api/authentication\n- https://docs.doola.com/api/non-us-formation.md\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Every request is authenticated with an API key sent in the `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: The doola team issues your first API key for each environment. After that, signed-in Partner Portal users create, revoke and\n    delete keys themselves.\n- type: oauth2\n  name: MCP OAuth\n  evidence: 'Every request except the public `/.well-known/*` discovery documents must carry an `Authorization: Bearer <token>` header.'\n  location: header\n  header: Authorization\n  token_url: /oauth2/token\n  authorize_url: /oauth2/authorize\n  how_to_obtain:\
  \ Clients follow the discovery documents and OAuth endpoints to obtain a bearer token via supported grants (authorization_code,\n    client_credentials, refresh_token).\ndocs: https://docs.doola.com/api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/doola/authentication/doola-authentication.yml
summary_line: 2 schemes
tags:
- Formation
- Tax
- Bookkeeping
- Analytics
- AI Co‑founder
- Compliance
- Business Services
- US Business
---
