---
anonymous_access: false
api_key_in: []
api_specs:
- filename: infinicept-adjustments-api-openapi.yml
  format: yaml
  label: Infinicept Adjustments API
  slug: infinicept-adjustments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-adjustments-api-openapi.yml
- filename: infinicept-bank-account-api-openapi.yml
  format: yaml
  label: Infinicept Bank Account API
  slug: infinicept-bank-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-bank-account-api-openapi.yml
- filename: infinicept-chargebacks-api-openapi.yml
  format: yaml
  label: Infinicept Chargebacks API
  slug: infinicept-chargebacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-chargebacks-api-openapi.yml
- filename: infinicept-close-reason-api-openapi.yml
  format: yaml
  label: Infinicept Close Reason API
  slug: infinicept-close-reason-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-close-reason-api-openapi.yml
- filename: infinicept-commands-api-openapi.yml
  format: yaml
  label: Infinicept Commands API
  slug: infinicept-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-commands-api-openapi.yml
- filename: infinicept-event-center-api-openapi.yml
  format: yaml
  label: Infinicept Event Center API
  slug: infinicept-event-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-event-center-api-openapi.yml
- filename: infinicept-funding-instructions-api-openapi.yml
  format: yaml
  label: Infinicept Funding Instructions API
  slug: infinicept-funding-instructions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-funding-instructions-api-openapi.yml
- filename: infinicept-funding-return-api-openapi.yml
  format: yaml
  label: Infinicept Funding Return API
  slug: infinicept-funding-return-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-funding-return-api-openapi.yml
- filename: infinicept-hold-release-reason-api-openapi.yml
  format: yaml
  label: Infinicept Hold Release Reason API
  slug: infinicept-hold-release-reason-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-hold-release-reason-api-openapi.yml
- filename: infinicept-merchant-api-openapi.yml
  format: yaml
  label: Infinicept Merchant API
  slug: infinicept-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-merchant-api-openapi.yml
- filename: infinicept-pending-deposits-api-openapi.yml
  format: yaml
  label: Infinicept Pending Deposits API
  slug: infinicept-pending-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-pending-deposits-api-openapi.yml
- filename: infinicept-reports-api-openapi.yml
  format: yaml
  label: Infinicept Reports API
  slug: infinicept-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-reports-api-openapi.yml
- filename: infinicept-risk-exception-api-openapi.yml
  format: yaml
  label: Infinicept Risk Exception API
  slug: infinicept-risk-exception-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-risk-exception-api-openapi.yml
- filename: infinicept-transaction-api-openapi.yml
  format: yaml
  label: Infinicept Transaction API
  slug: infinicept-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-transaction-api-openapi.yml
- filename: infinicept-user-api-openapi.yml
  format: yaml
  label: Infinicept User API
  slug: infinicept-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-user-api-openapi.yml
- filename: infinicept-webhooks-api-openapi.yml
  format: yaml
  label: Infinicept Webhooks API
  slug: infinicept-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-webhooks-api-openapi.yml
auth_types: []
description: Authentication uses API keys passed in request headers.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Infinicept Authentication
name_suffix: Authentication
oauth_flows: []
overview: Infinicept declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Infinicept
provider_slug: infinicept
scheme_count: 1
schemes:
- evidence: Your application can authenticate to the Backoffice API using API keys. For all API requests, the key ID is required for the X-AuthenticationKeyId header, and the key secret is required for the X-AuthenticationKeyValue header.
  header: X-AuthenticationKeyId
  how_to_obtain: Managed via Backoffice Settings page under Manage API Keys; keys are issued and the secret is shown once.
  location: header
  name: API Key
  type: apiKey
slug: infinicept-authentication
source_filename: infinicept-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.infinicept.com/docs/manage-backoffice-api-keys.md
source_yaml: "generated: '2026-12-04'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.infinicept.com/docs/manage-backoffice-api-keys.md\nsources:\n- https://developer.infinicept.com/docs/manage-backoffice-api-keys.md\n- https://developer.infinicept.com/docs/post-retrieve-merchant-gateway-credentials-endpoint.md\n- https://developer.infinicept.com/reference/credentials_retrievecredentials.md\n- https://developer.infinicept.com/reference/merchant_runfirstauth.md\ndescription: Authentication uses API keys passed in request headers.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Your application can authenticate to the Backoffice API using API keys. For all API requests, the key ID is required for the X-AuthenticationKeyId\n    header, and the key secret is required for the X-AuthenticationKeyValue header.\n  location: header\n  header: X-AuthenticationKeyId\n  how_to_obtain: Managed via Backoffice Settings page under Manage API Keys; keys\
  \ are issued and the secret is shown once.\nnote: The secret header is X-AuthenticationKeyValue, but the schema captures the primary identifier header; both are required for authentication.\ndocs: https://developer.infinicept.com/docs/manage-backoffice-api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/infinicept/authentication/infinicept-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Fintech
- Embedded Payments
- API Platform
- B2B
---
