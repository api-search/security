---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pier-applications-api-openapi.yml
  format: yaml
  label: Pier Finance Applications API
  slug: pier-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-applications-api-openapi.yml
- filename: pier-auth-api-openapi.yml
  format: yaml
  label: Pier Finance Auth API
  slug: pier-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-auth-api-openapi.yml
- filename: pier-borrowers-api-openapi.yml
  format: yaml
  label: Pier Finance Borrowers API
  slug: pier-borrowers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-borrowers-api-openapi.yml
- filename: pier-configuration-api-openapi.yml
  format: yaml
  label: Pier Finance Configuration API
  slug: pier-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-configuration-api-openapi.yml
- filename: pier-coverage-api-openapi.yml
  format: yaml
  label: Pier Finance Coverage API
  slug: pier-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-coverage-api-openapi.yml
- filename: pier-facilities-api-openapi.yml
  format: yaml
  label: Pier Finance Facilities API
  slug: pier-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-facilities-api-openapi.yml
- filename: pier-loanagreements-api-openapi.yml
  format: yaml
  label: Pier Finance Loan Agreements API
  slug: pier-loanagreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-loanagreements-api-openapi.yml
- filename: pier-payments-api-openapi.yml
  format: yaml
  label: Pier Finance Payments API
  slug: pier-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-payments-api-openapi.yml
- filename: pier-reconciliationreports-api-openapi.yml
  format: yaml
  label: Pier Finance Reconciliation Reports API
  slug: pier-reconciliationreports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-reconciliationreports-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pier Finance Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pier Finance declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pier Finance
provider_slug: pier
scheme_count: 1
schemes:
- evidence: Pier uses bearer auth to authenticate API requests. Call the /token endpoint using client_id and secret in the post body to get a JWT token. The token should be included in the Authorization header of all subsequent requests in the format of Bearer ${token} .
  header: Authorization
  how_to_obtain: Call the /token endpoint with client_id and secret in the POST body to receive a JWT token.
  location: header
  name: Bearer
  type: http-bearer
slug: pier-authentication
source_filename: pier-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.pier-finance.com/overview/quickstart/#authentication
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.pier-finance.com/overview/quickstart/#authentication\nsources:\n- https://docs.pier-finance.com/overview/quickstart/#authentication\n- https://docs.pier-finance.com/api-reference/applications_create/\n- https://docs.pier-finance.com/overview/quickstart/\n- https://docs.pier-finance.com/overview/quickstart/#starter-mode\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Pier uses bearer auth to authenticate API requests. Call the /token endpoint using client_id and secret in the post body to get a\n    JWT token. The token should be included in the Authorization header of all subsequent requests in the format of Bearer ${token} .\n  location: header\n  header: Authorization\n  how_to_obtain: Call the /token endpoint with client_id and secret in the POST body to receive a JWT token.\ndocs: https://docs.pier-finance.com/overview/quickstart/#authentication\n"
source_yaml_url: https://artifacts.apis.io/pier/authentication/pier-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Lending
- Lending Infrastructure
- Compliance
- Payments
- Buy Now Pay Later
- Fintech
- Credit
---
