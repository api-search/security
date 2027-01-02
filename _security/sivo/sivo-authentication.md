---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sivo-accounts-api-openapi.yml
  format: yaml
  label: Sivo Accounts API
  slug: sivo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-accounts-api-openapi.yml
- filename: sivo-api-authentication-api-openapi.yml
  format: yaml
  label: Sivo API authentication API
  slug: sivo-api-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-api-authentication-api-openapi.yml
- filename: sivo-balances-api-openapi.yml
  format: yaml
  label: Sivo Balances API
  slug: sivo-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-balances-api-openapi.yml
- filename: sivo-beneficiaries-api-openapi.yml
  format: yaml
  label: Sivo Beneficiaries API
  slug: sivo-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-beneficiaries-api-openapi.yml
- filename: sivo-borrowers-api-openapi.yml
  format: yaml
  label: Sivo Borrowers API
  slug: sivo-borrowers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-borrowers-api-openapi.yml
- filename: sivo-capital-api-openapi.yml
  format: yaml
  label: Sivo Capital API
  slug: sivo-capital-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-capital-api-openapi.yml
- filename: sivo-core-resources-api-openapi.yml
  format: yaml
  label: Sivo Core resources API
  slug: sivo-core-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-core-resources-api-openapi.yml
- filename: sivo-debt-line-management-api-openapi.yml
  format: yaml
  label: Sivo Debt Line Management API
  slug: sivo-debt-line-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-debt-line-management-api-openapi.yml
- filename: sivo-debt-lines-api-openapi.yml
  format: yaml
  label: Sivo Debt Lines API
  slug: sivo-debt-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-debt-lines-api-openapi.yml
- filename: sivo-loans-and-cards-api-openapi.yml
  format: yaml
  label: Sivo Loans and Cards API
  slug: sivo-loans-and-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-loans-and-cards-api-openapi.yml
- filename: sivo-oauth2-api-openapi.yml
  format: yaml
  label: Sivo Oauth2 API
  slug: sivo-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-oauth2-api-openapi.yml
- filename: sivo-payment-api-openapi.yml
  format: yaml
  label: Sivo Payment API
  slug: sivo-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-payment-api-openapi.yml
- filename: sivo-payments-and-disbursements-api-openapi.yml
  format: yaml
  label: Sivo Payments and Disbursements API
  slug: sivo-payments-and-disbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-payments-and-disbursements-api-openapi.yml
- filename: sivo-payments-api-openapi.yml
  format: yaml
  label: Sivo Payments API
  slug: sivo-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-payments-api-openapi.yml
- filename: sivo-receivables-api-openapi.yml
  format: yaml
  label: Sivo Receivables API
  slug: sivo-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-receivables-api-openapi.yml
- filename: sivo-snbx-api-openapi.yml
  format: yaml
  label: Sivo Snbx API
  slug: sivo-snbx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-snbx-api-openapi.yml
- filename: sivo-transactions-api-openapi.yml
  format: yaml
  label: Sivo Transactions API
  slug: sivo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-transactions-api-openapi.yml
- filename: sivo-yield-management-api-openapi.yml
  format: yaml
  label: Sivo Yield Management API
  slug: sivo-yield-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-yield-management-api-openapi.yml
auth_types: []
description: Sivo authentication. The current v3 Advance API (core.sivo.com) uses API keys; the v2 DaaS API (api.sivo.com/v1) uses an OAuth2 refresh-token / access-token exchange against auth.sivo.com. The migration guide states v3 replaces the OAuth2 exchange with an API key.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sivo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sivo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Sivo
provider_slug: sivo
scheme_count: 3
schemes:
- api: sivo-advance-api
  check_endpoint: GET /me returns the organization and caller behind the key
  evidence: 'The Sivo API uses API keys to authenticate requests. Send your key as the value of the `Authorization` header on every request:'
  format: the raw key as the whole header value (no Bearer prefix)
  header: Authorization
  how_to_obtain: Create and manage API keys in the Sivo dashboard under **Connections → API Keys**.
  key_prefixes:
    sk_live_: Live
    sk_snbx_: Sandbox
  location: header
  name: APIKeyAuth
  rotation: create new key, deploy, delete old key; deletion revokes immediately and cannot be undone
  scopes: none ("Keys have no scopes and don't expire")
  shown_once: true
  type: apiKey
- api: sivo-advance-api
  flows:
  - clientCredentials
  - authorizationCode
  name: OAuth2
  note: Declared in openapi/sivo-advance-api-openapi.yml (token URL https://core.sivo.com/oauth/token; OAuth client registration endpoints under /oauth/register). The guides describe API keys as the integration method.
  type: oauth2
- access_token_lifetime: 60 minutes
  api: sivo-daas-api
  docs: https://developer.sivo.com/reference/authentication
  evidence: 'Access Token: sometimes referred to as a "Session Token", this is a short-lived (60 minutes) token that is used to invoke the Sivo APIs.'
  name: DaaS refresh/access token
  refresh_token: retrieved from the Sivo application; acts as the main credential
  revoke_endpoint: https://auth.sivo.com/oauth2/revoke (revoke-a-refresh-token)
  token_endpoint: https://auth.sivo.com/oauth2/token (refresh-an-access-token)
  type: oauth2
slug: sivo-authentication
source_filename: sivo-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.sivo.com/docs/authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.sivo.com/docs/authentication\nsources:\n- https://docs.sivo.com/docs/authentication\n- https://developer.sivo.com/reference/authentication\n- https://docs.sivo.com/docs/migrating-from-v2\ndescription: Sivo authentication. The current v3 Advance API (core.sivo.com) uses API keys; the v2 DaaS API (api.sivo.com/v1) uses an OAuth2 refresh-token / access-token exchange against auth.sivo.com. The migration guide states v3 replaces the OAuth2 exchange with an API key.\nschemes:\n- type: apiKey\n  name: APIKeyAuth\n  api: sivo-advance-api\n  location: header\n  header: Authorization\n  format: the raw key as the whole header value (no Bearer prefix)\n  evidence: 'The Sivo API uses API keys to authenticate requests. Send your key as the value of the `Authorization` header on every request:'\n  how_to_obtain: Create and manage API keys in the Sivo dashboard under **Connections → API Keys**.\n  key_prefixes:\n    sk_snbx_:\
  \ Sandbox\n    sk_live_: Live\n  scopes: none (\"Keys have no scopes and don't expire\")\n  shown_once: true\n  rotation: create new key, deploy, delete old key; deletion revokes immediately and cannot be undone\n  check_endpoint: GET /me returns the organization and caller behind the key\n- type: oauth2\n  name: OAuth2\n  api: sivo-advance-api\n  flows:\n  - clientCredentials\n  - authorizationCode\n  note: Declared in openapi/sivo-advance-api-openapi.yml (token URL https://core.sivo.com/oauth/token; OAuth client registration endpoints under /oauth/register). The guides describe API keys as the integration method.\n- type: oauth2\n  name: DaaS refresh/access token\n  api: sivo-daas-api\n  token_endpoint: https://auth.sivo.com/oauth2/token (refresh-an-access-token)\n  revoke_endpoint: https://auth.sivo.com/oauth2/revoke (revoke-a-refresh-token)\n  access_token_lifetime: 60 minutes\n  evidence: 'Access Token: sometimes referred to as a \"Session Token\", this is a short-lived (60 minutes)\
  \ token that is used to invoke the Sivo APIs.'\n  refresh_token: retrieved from the Sivo application; acts as the main credential\n  docs: https://developer.sivo.com/reference/authentication\nerrors:\n- status: 401\n  cause: The Authorization header is missing, isn't a key Sivo recognizes, or has been deleted.\n- status: 403\n  cause: The key is valid but doesn't have permission for this operation.\ntransport: HTTPS required\ndocs: https://docs.sivo.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/sivo/authentication/sivo-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Fintech
- Embedded Finance
- Lending
- Debt Capital
- Payouts
- Debt as a Service
- Receivables
---
