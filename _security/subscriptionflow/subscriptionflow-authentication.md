---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: subscriptionflow-app-entitlements-api-openapi.yml
  format: yaml
  label: SubscriptionFlow App Entitlements API
  slug: subscriptionflow-app-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-app-entitlements-api-openapi.yml
- filename: subscriptionflow-app-purchases-api-openapi.yml
  format: yaml
  label: SubscriptionFlow App Purchases API
  slug: subscriptionflow-app-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-app-purchases-api-openapi.yml
- filename: subscriptionflow-contacts-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Contacts API
  slug: subscriptionflow-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-contacts-api-openapi.yml
- filename: subscriptionflow-creditnotes-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Credit Notes API
  slug: subscriptionflow-creditnotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-creditnotes-api-openapi.yml
- filename: subscriptionflow-customers-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Customers API
  slug: subscriptionflow-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-customers-api-openapi.yml
- filename: subscriptionflow-entitlements-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Entitlements API
  slug: subscriptionflow-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-entitlements-api-openapi.yml
- filename: subscriptionflow-invoices-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Invoices API
  slug: subscriptionflow-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-invoices-api-openapi.yml
- filename: subscriptionflow-planprice-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Plan Price API
  slug: subscriptionflow-planprice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-planprice-api-openapi.yml
- filename: subscriptionflow-plans-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Plans API
  slug: subscriptionflow-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-plans-api-openapi.yml
- filename: subscriptionflow-products-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Products API
  slug: subscriptionflow-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-products-api-openapi.yml
- filename: subscriptionflow-subscriptions-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Subscriptions API
  slug: subscriptionflow-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-subscriptions-api-openapi.yml
- filename: subscriptionflow-token-management-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Token Management API
  slug: subscriptionflow-token-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-token-management-api-openapi.yml
- filename: subscriptionflow-transactions-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Transactions API
  slug: subscriptionflow-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-transactions-api-openapi.yml
- filename: subscriptionflow-usages-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Usages API
  slug: subscriptionflow-usages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-usages-api-openapi.yml
- filename: subscriptionflow-users-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Users API
  slug: subscriptionflow-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-users-api-openapi.yml
- filename: subscriptionflow-payment-method-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Payment Method API
  slug: subscriptionflow-payment-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-payment-method-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: SubscriptionFlow Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: SubscriptionFlow secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: SubscriptionFlow
provider_slug: subscriptionflow
scheme_count: 4
schemes:
- description: 'SubscriptionFlow REST API client (Laravel Passport), client-credentials grant. The token must carry the

    `access-global-api` scope. Send as `Authorization: Bearer <access_token>`.'
  flows:
  - flow: clientCredentials
    scopes: 1
    tokenUrl: https://demo.subscriptionflow.com/oauth/token
  name: backendOAuth
  sources:
  - openapi/subscriptionflow-mobile-stores-openapi.yml
  - openapi/subscriptionflow-openapi.yml
  type: oauth2
- description: Issued account token (UUID) of the signed-in customer. Must be active (not revoked).
  in: header
  name: accountToken
  parameter: X-SF-Account-Token
  sources:
  - openapi/subscriptionflow-mobile-stores-openapi.yml
  type: apiKey
- description: The client secret returned once when the account token was issued.
  in: header
  name: clientSecret
  parameter: X-SF-Client-Secret
  sources:
  - openapi/subscriptionflow-mobile-stores-openapi.yml
  type: apiKey
- bearerFormat: JWT
  description: Google-signed OIDC token added by the Pub/Sub push subscription.
  name: pubsubOidc
  scheme: bearer
  sources:
  - openapi/subscriptionflow-mobile-stores-openapi.yml
  - openapi/subscriptionflow-openapi.yml
  type: http
slug: subscriptionflow-authentication
source_filename: subscriptionflow-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.subscriptionflow.com/api/documentation/\n- https://support.subscriptionflow.com/hc/en-us/articles/900004667566-How-To-Use-OAuth-Client\n- https://support.subscriptionflow.com/hc/en-us/articles/900005125903\n- https://www.subscriptionflow.com/mcp/\n- openapi/subscriptionflow-openapi.yml\n- openapi/subscriptionflow-mobile-stores-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: backendOAuth\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://demo.subscriptionflow.com/oauth/token\n    scopes: 1\n  description: 'SubscriptionFlow REST API client (Laravel Passport), client-credentials grant. The token must carry the\n\n    `access-global-api` scope. Send as `Authorization: Bearer <access_token>`.'\n  sources:\n  - openapi/subscriptionflow-mobile-stores-openapi.yml\n  - openapi/subscriptionflow-openapi.yml\n\
  - name: accountToken\n  type: apiKey\n  in: header\n  parameter: X-SF-Account-Token\n  description: Issued account token (UUID) of the signed-in customer. Must be active (not revoked).\n  sources:\n  - openapi/subscriptionflow-mobile-stores-openapi.yml\n- name: clientSecret\n  type: apiKey\n  in: header\n  parameter: X-SF-Client-Secret\n  description: The client secret returned once when the account token was issued.\n  sources:\n  - openapi/subscriptionflow-mobile-stores-openapi.yml\n- name: pubsubOidc\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Google-signed OIDC token added by the Pub/Sub push subscription.\n  sources:\n  - openapi/subscriptionflow-mobile-stores-openapi.yml\n  - openapi/subscriptionflow-openapi.yml\ndocs: https://support.subscriptionflow.com/hc/en-us/articles/900004667566-How-To-Use-OAuth-Client\ntoken_endpoint: https://{site}.subscriptionflow.com/oauth/token\ncredential_issuance: 'In the SubscriptionFlow app: Settings > API & Integrations >\
  \ OAuth Clients > Create Client generates a client ID and client secret; Revoke disables them.'\nflow: 'POST client_id, client_secret and grant_type=client_credentials (application/x-www-form-urlencoded) to https://{site}.subscriptionflow.com/oauth/token, then send Authorization: Bearer {access_token} on every request.'\nnotes:\n- The REST API spec declares a passport oauth2 scheme whose tokenUrl points at http://dev.subscriptionflow.com/oauth/token; the API reference prose names the tenant host https://{site}.subscriptionflow.com/oauth/token, which is what this profile records.\n- 'Mobile stores API: a backend (backendOAuth bearer) issues a per-customer account token + client secret, sent by the app as X-SF-Account-Token and X-SF-Client-Secret headers.'\n- 'MCP connector (https://mcp.subscriptionflow.com/mcp): OAuth 2.0 with dynamic client registration; users sign in with their SubscriptionFlow login, no API keys.'\n"
source_yaml_url: https://artifacts.apis.io/subscriptionflow/authentication/subscriptionflow-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- Subscription Management
- Recurring Billing
- Usage-Based Billing
- Invoicing
- Payments
- Entitlements
- Software-as-a-Service
---
