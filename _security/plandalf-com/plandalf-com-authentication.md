---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: plandalf-com-affiliate-sales-api-openapi.yml
  format: yaml
  label: Plandalf Affiliate sales API
  slug: plandalf-com-affiliate-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-affiliate-sales-api-openapi.yml
- filename: plandalf-com-checkouts-api-openapi.yml
  format: yaml
  label: Plandalf Checkouts API
  slug: plandalf-com-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-checkouts-api-openapi.yml
- filename: plandalf-com-customers-api-openapi.yml
  format: yaml
  label: Plandalf Customers API
  slug: plandalf-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-customers-api-openapi.yml
- filename: plandalf-com-discounts-api-openapi.yml
  format: yaml
  label: Plandalf Discounts API
  slug: plandalf-com-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-discounts-api-openapi.yml
- filename: plandalf-com-links-api-openapi.yml
  format: yaml
  label: Plandalf Links API
  slug: plandalf-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-links-api-openapi.yml
- filename: plandalf-com-offers-api-openapi.yml
  format: yaml
  label: Plandalf Offers API
  slug: plandalf-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-offers-api-openapi.yml
- filename: plandalf-com-organization-api-openapi.yml
  format: yaml
  label: Plandalf Organization API
  slug: plandalf-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-organization-api-openapi.yml
- filename: plandalf-com-prices-api-openapi.yml
  format: yaml
  label: Plandalf Prices API
  slug: plandalf-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-prices-api-openapi.yml
- filename: plandalf-com-products-api-openapi.yml
  format: yaml
  label: Plandalf Products API
  slug: plandalf-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-products-api-openapi.yml
- filename: plandalf-com-site-connection-api-openapi.yml
  format: yaml
  label: Plandalf Site connection API
  slug: plandalf-com-site-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-site-connection-api-openapi.yml
- filename: plandalf-com-subscriptions-api-openapi.yml
  format: yaml
  label: Plandalf Subscriptions API
  slug: plandalf-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-subscriptions-api-openapi.yml
- filename: plandalf-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Plandalf Webhook endpoints API
  slug: plandalf-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-webhook-endpoints-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Plandalf Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plandalf secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Plandalf
provider_slug: plandalf-com
scheme_count: 3
schemes:
- base_url: https://admin.plandalf.dev/api/v1
  description: 'Organization API key (`live_…` or `test_…`, from Settings → API Keys) or an OAuth access token issued to a connected app, sent as `Authorization: Bearer <token>`. Live and test keys reach the same catalog; a key only reaches records in its own organization.'
  issuance: Settings → API Keys → Create API Key
  key_prefixes:
  - live_
  - test_
  name: bearer
  scheme: bearer
  sources:
  - openapi/plandalf-com-openapi.yml
  - https://plandalf.com/docs/api/authentication
  type: http
- description: 'Same API key as a query parameter, for clients that cannot set headers. The docs recommend the header: query strings end up in logs.'
  in: query
  name: api_key
  parameter: api_key
  sources:
  - openapi/plandalf-com-openapi.yml
  - https://plandalf.com/docs/api/authentication
  type: apiKey
- description: 'OAuth access token issued to a connected app (such as the Plandalf WordPress plugin''s site connection). Sent in the same `Authorization: Bearer` header. Scoped to the endpoints the app needs; anything else returns `403`. Users can revoke a connection under Settings → Authorized Apps.'
  name: oauth2_site_connection
  sources:
  - https://plandalf.com/docs/api/authentication
  - https://plandalf.com/docs/api/site-connection
  type: oauth2
slug: plandalf-com-authentication
source_filename: plandalf-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://plandalf.com/docs/api/authentication\ndocs: https://plandalf.com/docs/api/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Organization API key (`live_…` or `test_…`, from Settings → API Keys)\n    or an OAuth access token issued to a connected app, sent as `Authorization: Bearer\n    <token>`. Live and test keys reach the same catalog; a key only reaches records\n    in its own organization.'\n  base_url: https://admin.plandalf.dev/api/v1\n  key_prefixes:\n  - live_\n  - test_\n  issuance: Settings → API Keys → Create API Key\n  sources:\n  - openapi/plandalf-com-openapi.yml\n  - https://plandalf.com/docs/api/authentication\n- name: api_key\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: 'Same API key as a query parameter, for clients that cannot set headers.\n    The\
  \ docs recommend the header: query strings end up in logs.'\n  sources:\n  - openapi/plandalf-com-openapi.yml\n  - https://plandalf.com/docs/api/authentication\n- name: oauth2_site_connection\n  type: oauth2\n  description: 'OAuth access token issued to a connected app (such as the Plandalf\n    WordPress plugin''s site connection). Sent in the same `Authorization: Bearer`\n    header. Scoped to the endpoints the app needs; anything else returns `403`.\n    Users can revoke a connection under Settings → Authorized Apps.'\n  sources:\n  - https://plandalf.com/docs/api/authentication\n  - https://plandalf.com/docs/api/site-connection\nsigned_identity:\n  description: Buyer identity for the browser SDK is a JWT signed with HS256 on the\n    server, using an API key as the HMAC secret and the key's ID in the token's `kid`\n    header. Verified by Plandalf against the organization's active API keys.\n  algorithm: HS256\n  claims:\n  - sub\n  - email\n  - name\n  - customer\n  - subscription\n\
  \  - grp\n  - mode\n  - referral_token\n  - iat\n  - exp\n  docs: https://plandalf.com/docs/developers/identify-buyers\nerror_responses:\n  '401':\n    body: '{\"error\": \"Invalid credentials\", \"code\": \"UNAUTHORIZED\"}'\n    description: Missing, wrong or deleted credential.\n"
source_yaml_url: https://artifacts.apis.io/plandalf-com/authentication/plandalf-com-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Checkout
- Payments
- Subscription
- Promotions
- Affiliates
- Automation
- Webhook
- Stripe
---
