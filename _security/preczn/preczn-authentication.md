---
anonymous_access: false
api_key_in: []
api_specs:
- filename: preczn-bin-lookup-api-openapi.yml
  format: yaml
  label: Preczn BIN Lookup API
  slug: preczn-bin-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-bin-lookup-api-openapi.yml
- filename: preczn-boarding-domains-api-openapi.yml
  format: yaml
  label: Preczn Boarding Domains API
  slug: preczn-boarding-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-boarding-domains-api-openapi.yml
- filename: preczn-boarding-form-templates-api-openapi.yml
  format: yaml
  label: Preczn Boarding Form Templates API
  slug: preczn-boarding-form-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-boarding-form-templates-api-openapi.yml
- filename: preczn-boarding-forms-api-openapi.yml
  format: yaml
  label: Preczn Boarding Forms API
  slug: preczn-boarding-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-boarding-forms-api-openapi.yml
- filename: preczn-loans-api-openapi.yml
  format: yaml
  label: Preczn Loans API
  slug: preczn-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-loans-api-openapi.yml
- filename: preczn-merchant-contacts-api-openapi.yml
  format: yaml
  label: Preczn Merchant Contacts API
  slug: preczn-merchant-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-merchant-contacts-api-openapi.yml
- filename: preczn-merchant-locations-api-openapi.yml
  format: yaml
  label: Preczn Merchant Locations API
  slug: preczn-merchant-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-merchant-locations-api-openapi.yml
- filename: preczn-merchant-vault-api-openapi.yml
  format: yaml
  label: Preczn Merchant Vault API
  slug: preczn-merchant-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-merchant-vault-api-openapi.yml
- filename: preczn-payment-processing-api-openapi.yml
  format: yaml
  label: Preczn Payment Processing API
  slug: preczn-payment-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-payment-processing-api-openapi.yml
- filename: preczn-payment-tokens-api-openapi.yml
  format: yaml
  label: Preczn Payment Tokens API
  slug: preczn-payment-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-payment-tokens-api-openapi.yml
- filename: preczn-plans-api-openapi.yml
  format: yaml
  label: Preczn Plans API
  slug: preczn-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-plans-api-openapi.yml
- filename: preczn-requirements-template-api-openapi.yml
  format: yaml
  label: Preczn Requirements Template API
  slug: preczn-requirements-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-requirements-template-api-openapi.yml
- filename: preczn-saq-api-openapi.yml
  format: yaml
  label: Preczn SAQ API
  slug: preczn-saq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-saq-api-openapi.yml
- filename: preczn-session-management-api-openapi.yml
  format: yaml
  label: Preczn Session Management API
  slug: preczn-session-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-session-management-api-openapi.yml
- filename: preczn-token-migrations-api-openapi.yml
  format: yaml
  label: Preczn Token Migrations API
  slug: preczn-token-migrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-token-migrations-api-openapi.yml
- filename: preczn-webhooks-api-api-openapi.yml
  format: yaml
  label: Preczn Webhooks API
  slug: preczn-webhooks-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preczn/openapi/preczn-webhooks-api-api-openapi.yml
auth_types: []
description: Authentication via API keys
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Preczn Authentication
name_suffix: Authentication
oauth_flows: []
overview: Preczn declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Preczn
provider_slug: preczn
scheme_count: 1
schemes:
- evidence: Use a private key for every endpoint in the API reference. Send it in the `x-api-key` header of each request, from your server only.
  header: x-api-key
  how_to_obtain: Generate a key in the Preczn Dashboard (Settings → API Keys).
  location: header
  name: API Key
  type: apiKey
slug: preczn-authentication
source_filename: preczn-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.preczn.com/docs/api-keys.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.preczn.com/docs/api-keys.md\nsources:\n- https://docs.preczn.com/docs/api-keys.md\n- https://docs.preczn.com/docs/manage-api-keys.md\n- https://docs.preczn.com/docs/mfa-setup.md\n- https://docs.preczn.com/docs/api-keys\ndescription: Authentication via API keys\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Use a private key for every endpoint in the API reference. Send it in the `x-api-key` header of each request, from your server only.\n  location: header\n  header: x-api-key\n  how_to_obtain: Generate a key in the Preczn Dashboard (Settings → API Keys).\ndocs: https://docs.preczn.com/docs/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/preczn/authentication/preczn-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data
- Technology
- Platform
---
