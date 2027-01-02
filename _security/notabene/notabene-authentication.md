---
anonymous_access: false
api_key_in: []
api_specs:
- filename: overview
  format: yaml
  label: Notabene Node API (v2.1)
  slug: notabene-node-api-v21
  spec_type: Postman
  url: https://www.postman.com/notabene/notabene-public-travel-rule-apis/overview
- filename: notabene-address-ownership-api-openapi.yml
  format: yaml
  label: Notabene Address Ownership API
  slug: notabene-address-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-address-ownership-api-openapi.yml
- filename: notabene-audit-log-api-openapi.yml
  format: yaml
  label: Notabene Audit Log API
  slug: notabene-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-audit-log-api-openapi.yml
- filename: notabene-baselinesecurity-api-openapi.yml
  format: yaml
  label: Notabene Baseline Security API
  slug: notabene-baselinesecurity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-baselinesecurity-api-openapi.yml
- filename: notabene-entities-api-openapi.yml
  format: yaml
  label: Notabene Entities API
  slug: notabene-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-entities-api-openapi.yml
- filename: notabene-entity-api-openapi.yml
  format: yaml
  label: Notabene Entity API
  slug: notabene-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-entity-api-openapi.yml
- filename: notabene-members-api-openapi.yml
  format: yaml
  label: Notabene Members API
  slug: notabene-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-members-api-openapi.yml
- filename: notabene-network-api-openapi.yml
  format: yaml
  label: Notabene Network API
  slug: notabene-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-network-api-openapi.yml
- filename: notabene-pii-api-openapi.yml
  format: yaml
  label: Notabene PII API
  slug: notabene-pii-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-pii-api-openapi.yml
- filename: notabene-relationships-api-openapi.yml
  format: yaml
  label: Notabene Relationships API
  slug: notabene-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-relationships-api-openapi.yml
- filename: notabene-transfer-checks-api-openapi.yml
  format: yaml
  label: Notabene Transfer Checks API
  slug: notabene-transfer-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-transfer-checks-api-openapi.yml
- filename: notabene-transfer-operations-api-openapi.yml
  format: yaml
  label: Notabene Transfer Operations API
  slug: notabene-transfer-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-transfer-operations-api-openapi.yml
- filename: notabene-transfers-api-openapi.yml
  format: yaml
  label: Notabene Transfers API
  slug: notabene-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-transfers-api-openapi.yml
auth_types: []
description: Notabene authenticates server-to-server calls with an OAuth 2.0 client credentials grant against a token endpoint, then uses the returned bearer access token as an Authorization Bearer header on every API call. Frontends that must call Notabene on behalf of one customer use short-lived delegate tokens the backend mints for that customer.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Notabene Authentication
name_suffix: Authentication
oauth_flows: []
overview: Notabene declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Notabene
provider_slug: notabene
scheme_count: 3
schemes:
- audience_required: true
  audiences:
    production_eu: https://eu-a.notabene.id
    production_us: https://us-a.notabene.id
    sandbox: https://sandbox.notabene.id
  bearer_format: JWT
  credential: Client ID + Client Secret, created in dashboard under Developers > API Credentials. Up to 3 credentials per institution. Secret is shown once; store in a secrets manager.
  description: OAuth 2.0 client_credentials flow. The `audience` parameter is required and selects the environment the token is valid for; credentials and audience must come from the same environment.
  grant: client_credentials
  header: 'Authorization: Bearer <access_token>'
  token_lifetime: Varies; use the `expires_in` field returned with the token (example in docs is 86400 seconds).
  token_url: https://auth.notabene.id/oauth/token
  token_url_us: https://us.auth.notabene.id/oauth/token
  type: oauth2
- default_scopes:
  - read:transfer
  - read:vasp
  - read:walletproof
  - create:address
  derived_from: oauth2
  description: Short-lived JWT tokens scoped to one customer, minted by the backend via `POST /v1/entities/{entityDID}/delegate-token` and passed to the frontend or to the Embedded SDK. Only valid on routes under `/v1/customers/{customer_ref}/`.
  lifetime: 1 hour
  origins_required: true
  revoke_endpoint: POST /v1/entities/{entityDID}/delegate-token/revoke-all
  type: delegate_token
- description: Dashboard sign-in only, through the customer's identity provider via SAML or OIDC. Supported providers include Okta (SAML), Microsoft Entra ID (SAML or OIDC), Microsoft ADFS (SAML), Google Workspace (SAML), OneLogin (SAML), and Generic SAML/OIDC. Set up via a support-issued link. Covers only the dashboard; the API continues to use OAuth 2.0 client credentials.
  docs: https://devx.notabene.id/v2.1/docs/sso-v21
  type: sso
slug: notabene-authentication
source_filename: notabene-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://devx.notabene.id/v2.1/docs/auth-v21\nname: Notabene authentication\ndescription: Notabene authenticates server-to-server calls with an OAuth 2.0 client\n  credentials grant against a token endpoint, then uses the returned bearer access\n  token as an Authorization Bearer header on every API call. Frontends that must call\n  Notabene on behalf of one customer use short-lived delegate tokens the backend\n  mints for that customer.\nschemes:\n- type: oauth2\n  grant: client_credentials\n  token_url: https://auth.notabene.id/oauth/token\n  token_url_us: https://us.auth.notabene.id/oauth/token\n  audience_required: true\n  audiences:\n    sandbox: https://sandbox.notabene.id\n    production_eu: https://eu-a.notabene.id\n    production_us: https://us-a.notabene.id\n  bearer_format: JWT\n  header: 'Authorization: Bearer <access_token>'\n  credential: 'Client ID + Client Secret, created in dashboard under Developers >\n   \
  \ API Credentials. Up to 3 credentials per institution. Secret is shown once; store\n    in a secrets manager.'\n  token_lifetime: Varies; use the `expires_in` field returned with the token (example\n    in docs is 86400 seconds).\n  description: OAuth 2.0 client_credentials flow. The `audience` parameter is required\n    and selects the environment the token is valid for; credentials and audience must\n    come from the same environment.\n- type: delegate_token\n  derived_from: oauth2\n  description: Short-lived JWT tokens scoped to one customer, minted by the backend\n    via `POST /v1/entities/{entityDID}/delegate-token` and passed to the frontend\n    or to the Embedded SDK. Only valid on routes under `/v1/customers/{customer_ref}/`.\n  lifetime: 1 hour\n  default_scopes:\n  - read:transfer\n  - read:vasp\n  - read:walletproof\n  - create:address\n  origins_required: true\n  revoke_endpoint: POST /v1/entities/{entityDID}/delegate-token/revoke-all\n- type: sso\n  description: Dashboard\
  \ sign-in only, through the customer's identity provider via\n    SAML or OIDC. Supported providers include Okta (SAML), Microsoft Entra ID (SAML\n    or OIDC), Microsoft ADFS (SAML), Google Workspace (SAML), OneLogin (SAML), and\n    Generic SAML/OIDC. Set up via a support-issued link. Covers only the dashboard;\n    the API continues to use OAuth 2.0 client credentials.\n  docs: https://devx.notabene.id/v2.1/docs/sso-v21\nip_allowlist:\n  status: upcoming\n  description: Notabene will accept API calls only from pre-registered IP addresses.\n    Allowlist is collected per environment during onboarding via support@notabene.id.\n  source: https://devx.notabene.id/v2.1/docs/create-account-v21\nenvironments:\n  sandbox:\n    base_url: https://api.sandbox.notabene.id\n    audience: https://sandbox.notabene.id\n  production_eu:\n    base_url: https://api.eu-a.notabene.id\n    audience: https://eu-a.notabene.id\n  production_us:\n    base_url: https://api.us-a.notabene.id\n    audience: https://us-a.notabene.id\n\
  docs: https://devx.notabene.id/v2.1/docs/auth-v21\n"
source_yaml_url: https://artifacts.apis.io/notabene/authentication/notabene-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Crypto Compliance
- Travel Rule
- Stablecoin Payments
- Transaction Authorization
- Digital Assets
- Blockchain
- Regulations
---
