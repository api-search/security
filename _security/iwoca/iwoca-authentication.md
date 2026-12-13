---
anonymous_access: false
api_key_in: []
api_specs:
- filename: iwoca-application-api-openapi.yml
  format: yaml
  label: Iwoca Application API
  slug: iwoca-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-application-api-openapi.yml
- filename: iwoca-authentication-check-api-openapi.yml
  format: yaml
  label: Iwoca Authentication Check API
  slug: iwoca-authentication-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-authentication-check-api-openapi.yml
- filename: iwoca-customer-api-openapi.yml
  format: yaml
  label: Iwoca Customer API
  slug: iwoca-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-customer-api-openapi.yml
- filename: iwoca-developer-portal-api-openapi.yml
  format: yaml
  label: Iwoca Developer Portal API
  slug: iwoca-developer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-developer-portal-api-openapi.yml
- filename: iwoca-documents-api-openapi.yml
  format: yaml
  label: Iwoca Documents API
  slug: iwoca-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-documents-api-openapi.yml
- filename: iwoca-eligibility-check-api-openapi.yml
  format: yaml
  label: Iwoca Eligibility check API
  slug: iwoca-eligibility-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-eligibility-check-api-openapi.yml
- filename: iwoca-funding-account-details-api-openapi.yml
  format: yaml
  label: Iwoca Funding Account Details API
  slug: iwoca-funding-account-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-funding-account-details-api-openapi.yml
- filename: iwoca-fundings-api-openapi.yml
  format: yaml
  label: Iwoca Fundings API
  slug: iwoca-fundings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-fundings-api-openapi.yml
- filename: iwoca-introducers-api-openapi.yml
  format: yaml
  label: Iwoca Introducers API
  slug: iwoca-introducers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-introducers-api-openapi.yml
- filename: iwoca-login-link-api-openapi.yml
  format: yaml
  label: Iwoca Login Link API
  slug: iwoca-login-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-login-link-api-openapi.yml
- filename: iwoca-offers-api-openapi.yml
  format: yaml
  label: Iwoca Offers API
  slug: iwoca-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-offers-api-openapi.yml
- filename: iwoca-prequalification-api-openapi.yml
  format: yaml
  label: Iwoca Prequalification API
  slug: iwoca-prequalification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-prequalification-api-openapi.yml
- filename: iwoca-repayment-schedule-api-openapi.yml
  format: yaml
  label: Iwoca Repayment Schedule API
  slug: iwoca-repayment-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-repayment-schedule-api-openapi.yml
- filename: iwoca-sandbox-api-openapi.yml
  format: yaml
  label: Iwoca Sandbox API
  slug: iwoca-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-sandbox-api-openapi.yml
- filename: iwoca-select-api-openapi.yml
  format: yaml
  label: Iwoca Select API
  slug: iwoca-select-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-select-api-openapi.yml
- filename: iwoca-webhook-management-api-openapi.yml
  format: yaml
  label: Iwoca Webhook Management API
  slug: iwoca-webhook-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-webhook-management-api-openapi.yml
- filename: iwoca-webhooks-api-openapi.yml
  format: yaml
  label: Iwoca Webhooks API
  slug: iwoca-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-webhooks-api-openapi.yml
auth_types: []
description: Bearer token authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Iwoca Authentication
name_suffix: Authentication
oauth_flows: []
overview: Iwoca declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Iwoca
provider_slug: iwoca
scheme_count: 1
schemes:
- evidence: 'Make every request over HTTPS and authenticate with a Bearer token in the `Authorization` header:'
  header: Authorization
  how_to_obtain: After discussing your integration plans with iwoca, you'll be invited to the Partner Developer Portal where you can retrieve your sandbox API token.
  location: header
  name: Bearer token
  type: http-bearer
slug: iwoca-authentication
source_filename: iwoca-authentication.yml
source_heading: Authentication Profile
source_url: https://lending-api-docs.iwoca.co.uk/guides/getting-started/authentication.md
source_yaml: "generated: '2026-12-04'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://lending-api-docs.iwoca.co.uk/guides/getting-started/authentication.md\nsources:\n- https://lending-api-docs.iwoca.co.uk/guides/getting-started/authentication.md\n- https://lending-api-docs.iwoca.co.uk/api-reference/uk/v2.2/authentication-check/get-authentication-check.md\n- https://lending-api-docs.iwoca.co.uk/guides/getting-started/ai-integration.md\n- https://lending-api-docs.iwoca.co.uk/guides/getting-started/flexi-loan.md\ndescription: Bearer token authentication\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Make every request over HTTPS and authenticate with a Bearer token in the `Authorization` header:'\n  location: header\n  header: Authorization\n  how_to_obtain: After discussing your integration plans with iwoca, you'll be invited to the Partner Developer Portal where you can retrieve\n    your sandbox API token.\ndocs: https://lending-api-docs.iwoca.co.uk/guides/getting-started/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/iwoca/authentication/iwoca-authentication.yml
summary_line: 1 scheme
tags:
- Finance
- Small Business
- Loans
- Credit Cards
- United Kingdom
---
