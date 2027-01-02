---
anonymous_access: false
api_key_in: []
api_specs:
- filename: osigu-account-receivables-api-openapi.yml
  format: yaml
  label: Osigu Account Receivables API
  slug: osigu-account-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-account-receivables-api-openapi.yml
- filename: osigu-accounts-receivable-api-openapi.yml
  format: yaml
  label: Osigu Accounts Receivable API
  slug: osigu-accounts-receivable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-accounts-receivable-api-openapi.yml
- filename: osigu-arc-api-openapi.yml
  format: yaml
  label: Osigu Arc API
  slug: osigu-arc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-arc-api-openapi.yml
- filename: osigu-cashout-requests-api-openapi.yml
  format: yaml
  label: Osigu Cashout Requests API
  slug: osigu-cashout-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-cashout-requests-api-openapi.yml
- filename: osigu-charges-api-openapi.yml
  format: yaml
  label: Osigu Charges API
  slug: osigu-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-charges-api-openapi.yml
- filename: osigu-claims-api-openapi.yml
  format: yaml
  label: Osigu Claims API
  slug: osigu-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-claims-api-openapi.yml
- filename: osigu-countries-api-openapi.yml
  format: yaml
  label: Osigu Countries API
  slug: osigu-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-countries-api-openapi.yml
- filename: osigu-documents-api-openapi.yml
  format: yaml
  label: Osigu Documents API
  slug: osigu-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-documents-api-openapi.yml
- filename: osigu-drugs-interactions-api-openapi.yml
  format: yaml
  label: Osigu Drugs Interactions API
  slug: osigu-drugs-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-drugs-interactions-api-openapi.yml
- filename: osigu-ehr-api-openapi.yml
  format: yaml
  label: Osigu Ehr API
  slug: osigu-ehr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-ehr-api-openapi.yml
- filename: osigu-oauth-api-openapi.yml
  format: yaml
  label: Osigu OAuth API
  slug: osigu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-oauth-api-openapi.yml
- filename: osigu-providers-api-openapi.yml
  format: yaml
  label: Osigu Providers API
  slug: osigu-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-providers-api-openapi.yml
- filename: osigu-registration-requests-api-openapi.yml
  format: yaml
  label: Osigu Registration Requests API
  slug: osigu-registration-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-registration-requests-api-openapi.yml
- filename: osigu-settlements-api-openapi.yml
  format: yaml
  label: Osigu Settlements API
  slug: osigu-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-settlements-api-openapi.yml
- filename: osigu-sponsors-api-openapi.yml
  format: yaml
  label: Osigu Sponsors API
  slug: osigu-sponsors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-sponsors-api-openapi.yml
- filename: osigu-support-files-api-openapi.yml
  format: yaml
  label: Osigu Support Files API
  slug: osigu-support-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-support-files-api-openapi.yml
auth_types: []
description: Osigu Payments API uses OAuth 2.0 client credentials grant type.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Osigu Authentication
name_suffix: Authentication
oauth_flows: []
overview: Osigu declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Osigu
provider_slug: osigu
scheme_count: 2
schemes:
- evidence: Osigu Payments uses **OAuth 2.0** with the **client credentials grant type** for secure, machine-to-machine communication.
  flows:
  - client_credentials
  how_to_obtain: Obtain a client ID and client secret by contacting your Customer Success agent.
  name: Osigu OAuth2
  scopes:
  - read
  - write
  token_url: https://sandbox.osigu.com/v1/oauth/token?grant_type=client_credentials
  type: oauth2
- evidence: Once you have an access token, it must be included in the `Authorization` header for every API request.
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
slug: osigu-authentication
source_filename: osigu-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.osigu.com/docs/setup-authentication.md
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.osigu.com/docs/setup-authentication.md\nsources:\n- https://developers.osigu.com/docs/setup-authentication.md\n- https://developers.osigu.com/reference/authentication.md\n- https://developers.osigu.com/docs/setup-authentication\n- https://developers.osigu.com/reference/client-credentials-access-token.md\ndescription: Osigu Payments API uses OAuth 2.0 client credentials grant type.\nschemes:\n- type: oauth2\n  name: Osigu OAuth2\n  evidence: Osigu Payments uses **OAuth 2.0** with the **client credentials grant type** for secure, machine-to-machine communication.\n  flows:\n  - client_credentials\n  token_url: https://sandbox.osigu.com/v1/oauth/token?grant_type=client_credentials\n  scopes:\n  - read\n  - write\n  how_to_obtain: Obtain a client ID and client secret by contacting your Customer Success agent.\n- type: http-bearer\n  name: Bearer token\n  evidence:\
  \ Once you have an access token, it must be included in the `Authorization` header for every API request.\n  location: header\n  header: Authorization\ndocs: https://developers.osigu.com/docs/setup-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/osigu/authentication/osigu-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Healthcare
- Artificial Intelligence
- Revenue Cycle
- Claims Management
---
