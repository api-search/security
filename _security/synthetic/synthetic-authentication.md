---
anonymous_access: false
api_key_in: []
api_specs:
- filename: synthetic-asset-accounts-api-openapi.yml
  format: yaml
  label: Synthetic Asset accounts API
  slug: synthetic-asset-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-asset-accounts-api-openapi.yml
- filename: synthetic-contracts-api-openapi.yml
  format: yaml
  label: Synthetic Contracts API
  slug: synthetic-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-contracts-api-openapi.yml
- filename: synthetic-customers-api-openapi.yml
  format: yaml
  label: Synthetic Customers API
  slug: synthetic-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-customers-api-openapi.yml
- filename: synthetic-general-ledger-accounts-api-openapi.yml
  format: yaml
  label: Synthetic General ledger accounts API
  slug: synthetic-general-ledger-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-general-ledger-accounts-api-openapi.yml
- filename: synthetic-import-files-api-openapi.yml
  format: yaml
  label: Synthetic Import files API
  slug: synthetic-import-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-import-files-api-openapi.yml
- filename: synthetic-invoices-api-openapi.yml
  format: yaml
  label: Synthetic Invoices API
  slug: synthetic-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-invoices-api-openapi.yml
- filename: synthetic-liability-accounts-api-openapi.yml
  format: yaml
  label: Synthetic Liability accounts API
  slug: synthetic-liability-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-liability-accounts-api-openapi.yml
- filename: synthetic-payments-api-openapi.yml
  format: yaml
  label: Synthetic Payments API
  slug: synthetic-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-payments-api-openapi.yml
- filename: synthetic-system-api-openapi.yml
  format: yaml
  label: Synthetic System API
  slug: synthetic-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-system-api-openapi.yml
- filename: synthetic-usage-api-openapi.yml
  format: yaml
  label: Synthetic Usage API
  slug: synthetic-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthetic/openapi/synthetic-usage-api-openapi.yml
auth_types: []
description: Authentication schemes for Synthetic API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Synthetic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Synthetic declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Synthetic
provider_slug: synthetic
scheme_count: 1
schemes:
- evidence: Authenticate each request with an API key, sent as a bearer token.
  header: Authorization
  how_to_obtain: Create a key in Settings → API keys and copy the secret when it is shown.
  location: header
  name: Bearer
  type: http-bearer
slug: synthetic-authentication
source_filename: synthetic-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.synthetic.ai/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.synthetic.ai/authentication.md\nsources:\n- https://docs.synthetic.ai/authentication.md\n- https://docs.synthetic.ai/api-reference/system/api-key.md\ndescription: Authentication schemes for Synthetic API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Authenticate each request with an API key, sent as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings → API keys and copy the secret when it is shown.\ndocs: https://docs.synthetic.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/synthetic/authentication/synthetic-authentication.yml
summary_line: 1 scheme
tags:
- Accounting
- Billing
- Bookkeeping
- Invoicing
- Contracts
- Finance
- Usage-Based Billing
- Company
---
