---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trovata-payments-api-openapi.yml
  format: yaml
  label: Trovata Payments API
  slug: trovata-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-payments-api-openapi.yml
- filename: trovata-accounts-api-openapi.yml
  format: yaml
  label: Trovata Accounts API
  slug: trovata-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-accounts-api-openapi.yml
- filename: trovata-balances-api-openapi.yml
  format: yaml
  label: Trovata Balances API
  slug: trovata-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-balances-api-openapi.yml
- filename: trovata-exports-api-openapi.yml
  format: yaml
  label: Trovata Exports API
  slug: trovata-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-exports-api-openapi.yml
- filename: trovata-invoices-api-openapi.yml
  format: yaml
  label: Trovata Invoices API
  slug: trovata-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-invoices-api-openapi.yml
- filename: trovata-manual-institutions-api-openapi.yml
  format: yaml
  label: Trovata Manual Institutions API
  slug: trovata-manual-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-manual-institutions-api-openapi.yml
- filename: trovata-reconciliation-api-openapi.yml
  format: yaml
  label: Trovata Reconciliation API
  slug: trovata-reconciliation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-reconciliation-api-openapi.yml
- filename: trovata-reports-api-openapi.yml
  format: yaml
  label: Trovata Reports API
  slug: trovata-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-reports-api-openapi.yml
- filename: trovata-transactions-api-openapi.yml
  format: yaml
  label: Trovata Transactions API
  slug: trovata-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-transactions-api-openapi.yml
auth_types: []
description: 'Authentication uses three API security keys: `appid`, `secret`, and `companyid`.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Trovata Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trovata declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Trovata
provider_slug: trovata
scheme_count: 1
schemes:
- evidence: You will need to grab 3 important pieces of information from this section to use the APIs in the API reference. These are the `secret`, `appid`, and `companyid`. These are your API security keys, and are always accessible from Developer Portal
  how_to_obtain: Create an application in the Trovata or Liquidity+ Developer Portal; the APP ID, Secret, and Company ID are displayed on the application details page.
  name: API Key
  type: apiKey
slug: trovata-authentication
source_filename: trovata-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.trovata.io/docs/getting-started.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.trovata.io/docs/getting-started.md\nsources:\n- https://docs.trovata.io/docs/getting-started.md\n- https://docs.trovata.io/docs/trovata-api-onboarding-guide.md\n- https://docs.trovata.io/docs/getting-started\n- https://docs.trovata.io/docs/trovata-api-onboarding-guide\ndescription: 'Authentication uses three API security keys: `appid`, `secret`, and `companyid`.'\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: You will need to grab 3 important pieces of information from this section to use the APIs in the API reference. These are the `secret`,\n    `appid`, and `companyid`. These are your API security keys, and are always accessible from Developer Portal\n  how_to_obtain: Create an application in the Trovata or Liquidity+ Developer Portal; the APP ID, Secret, and Company ID are displayed on the\n    application details page.\nnote: The documentation does not\
  \ specify whether the keys are sent in headers, query parameters, or the request body.\ndocs: https://docs.trovata.io/docs/getting-started.md\n"
source_yaml_url: https://artifacts.apis.io/trovata/authentication/trovata-authentication.yml
summary_line: 1 scheme
tags:
- Finance
- Treasury
- Cash Management
- API Platform
- Fintech
---
