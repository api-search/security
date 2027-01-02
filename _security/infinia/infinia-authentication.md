---
anonymous_access: false
api_key_in: []
api_specs:
- filename: infinia-accounts-api-openapi.yml
  format: yaml
  label: Accounts API
  slug: accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-accounts-api-openapi.yml
- filename: infinia-account-owners-api-openapi.yml
  format: yaml
  label: Infinia Account Owners API
  slug: infinia-account-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-account-owners-api-openapi.yml
- filename: infinia-audits-api-openapi.yml
  format: yaml
  label: Infinia Audits API
  slug: infinia-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-audits-api-openapi.yml
- filename: infinia-bank-account-validation-api-openapi.yml
  format: yaml
  label: Infinia Bank Account Validation API
  slug: infinia-bank-account-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-bank-account-validation-api-openapi.yml
- filename: infinia-cases-api-openapi.yml
  format: yaml
  label: Infinia Cases API
  slug: infinia-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-cases-api-openapi.yml
- filename: infinia-claims-api-openapi.yml
  format: yaml
  label: Infinia Claims API
  slug: infinia-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-claims-api-openapi.yml
- filename: infinia-internal-transfer-fx-api-openapi.yml
  format: yaml
  label: Infinia Internal Transfer & FX API
  slug: infinia-internal-transfer-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-internal-transfer-fx-api-openapi.yml
- filename: infinia-onboarding-api-openapi.yml
  format: yaml
  label: Infinia Onboarding API
  slug: infinia-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-onboarding-api-openapi.yml
- filename: infinia-payins-api-openapi.yml
  format: yaml
  label: Infinia Payins API
  slug: infinia-payins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-payins-api-openapi.yml
- filename: infinia-payouts-api-openapi.yml
  format: yaml
  label: Infinia Payouts API
  slug: infinia-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-payouts-api-openapi.yml
- filename: infinia-troubleshooting-api-openapi.yml
  format: yaml
  label: Infinia Troubleshooting API
  slug: infinia-troubleshooting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-troubleshooting-api-openapi.yml
- filename: infinia-webhooks-api-openapi.yml
  format: yaml
  label: Infinia Webhooks API
  slug: infinia-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for Infinia API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Infinia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Infinia declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Infinia
provider_slug: infinia
scheme_count: 1
schemes:
- evidence: Infinia uses HTTP Basic authentication. Every request includes an `Authorization` header built from your `secretId` and `secretPassword`, which your Infinia integration contact provides.
  header: Authorization
  how_to_obtain: Provided by your Infinia integration contact; use the `secretId` and `secretPassword` values.
  location: header
  name: Basic
  type: http-basic
slug: infinia-authentication
source_filename: infinia-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.infiniaweb.com/reference/authentication.md
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.infiniaweb.com/reference/authentication.md\nsources:\n- https://docs.infiniaweb.com/reference/authentication.md\n- https://docs.infiniaweb.com/docs/onboarding.md\n- https://docs.infiniaweb.com/reference/getting-started-webhooks.md\ndescription: Authentication schemes for Infinia API\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: Infinia uses HTTP Basic authentication. Every request includes an `Authorization` header built from your `secretId` and `secretPassword`,\n    which your Infinia integration contact provides.\n  location: header\n  header: Authorization\n  how_to_obtain: Provided by your Infinia integration contact; use the `secretId` and `secretPassword` values.\nnote: Acting on behalf of a child company is done by adding the `X-Company-Id` header, but it uses the same HTTP Basic credentials.\ndocs: https://docs.infiniaweb.com/reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/infinia/authentication/infinia-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Banking as a Service
- Virtual Accounts
- Cross-Border Payments
- Fintech Infrastructure
- Stablecoins
- Real-Time Payments
---
