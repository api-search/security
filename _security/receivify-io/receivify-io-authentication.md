---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: receivify-io-api-keys-api-openapi.yml
  format: yaml
  label: Receivify API keys API
  slug: receivify-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-api-keys-api-openapi.yml
- filename: receivify-io-catalogue-api-openapi.yml
  format: yaml
  label: Receivify Catalogue API
  slug: receivify-io-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-catalogue-api-openapi.yml
- filename: receivify-io-forwarding-api-openapi.yml
  format: yaml
  label: Receivify Forwarding API
  slug: receivify-io-forwarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-forwarding-api-openapi.yml
- filename: receivify-io-invoices-api-openapi.yml
  format: yaml
  label: Receivify Invoices API
  slug: receivify-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-invoices-api-openapi.yml
- filename: receivify-io-payment-links-api-openapi.yml
  format: yaml
  label: Receivify Payment links API
  slug: receivify-io-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-payment-links-api-openapi.yml
- filename: receivify-io-payouts-api-openapi.yml
  format: yaml
  label: Receivify Payouts API
  slug: receivify-io-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-payouts-api-openapi.yml
- filename: receivify-io-public-api-openapi.yml
  format: yaml
  label: Receivify Public API
  slug: receivify-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-public-api-openapi.yml
- filename: receivify-io-recurring-api-openapi.yml
  format: yaml
  label: Receivify Recurring API
  slug: receivify-io-recurring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-recurring-api-openapi.yml
- filename: receivify-io-security-api-openapi.yml
  format: yaml
  label: Receivify Security API
  slug: receivify-io-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-security-api-openapi.yml
- filename: receivify-io-settings-api-openapi.yml
  format: yaml
  label: Receivify Settings API
  slug: receivify-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-settings-api-openapi.yml
- filename: receivify-io-storefront-api-openapi.yml
  format: yaml
  label: Receivify Storefront API
  slug: receivify-io-storefront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-storefront-api-openapi.yml
- filename: receivify-io-system-api-openapi.yml
  format: yaml
  label: Receivify System API
  slug: receivify-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-system-api-openapi.yml
- filename: receivify-io-telegram-api-openapi.yml
  format: yaml
  label: Receivify Telegram API
  slug: receivify-io-telegram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-telegram-api-openapi.yml
- filename: receivify-io-tickers-api-openapi.yml
  format: yaml
  label: Receivify Tickers API
  slug: receivify-io-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-tickers-api-openapi.yml
- filename: receivify-io-two-factor-api-openapi.yml
  format: yaml
  label: Receivify Two Factor API
  slug: receivify-io-two-factor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-two-factor-api-openapi.yml
- filename: receivify-io-webhooks-api-openapi.yml
  format: yaml
  label: Receivify Webhooks API
  slug: receivify-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receivify-io/openapi/receivify-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Receivify Authentication
name_suffix: Authentication
oauth_flows: []
overview: Receivify secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Receivify
provider_slug: receivify-io
scheme_count: 2
schemes:
- description: '`Authorization: Bearer rcv_live_…`. The merchant''s API key. Issue and revoke keys with

    `/api/v1/keys`. The raw secret is shown exactly once, at creation, and is never stored — a

    lost key cannot be recovered, only revoked and replaced.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/receivify-io-openapi.yml
  type: http
- description: 'The dashboard''s HttpOnly session cookie. It is accepted wherever

    it accepts a bearer key, which is why the browser dashboard can call `/api/v1` directly.

    **SDKs should never use this** — it is established by `/api/auth/login`, which is outside

    the SDK surface. A state-changing request (POST/PUT/PATCH/DELETE) made with the cookie must

    be same-origin (`Origin` / `Sec-Fetch-Site`); a cross-site one i'
  in: cookie
  name: sessionCookie
  parameter: rcv_session
  sources:
  - openapi/receivify-io-openapi.yml
  type: apiKey
slug: receivify-io-authentication
source_filename: receivify-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: derived\nsource: openapi/receivify-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: |-\n    `Authorization: Bearer rcv_live_…`. The merchant's API key. Issue and revoke keys with\n    `/api/v1/keys`. The raw secret is shown exactly once, at creation, and is never stored — a\n    lost key cannot be recovered, only revoked and replaced.\n  sources:\n  - openapi/receivify-io-openapi.yml\n- name: sessionCookie\n  type: apiKey\n  in: cookie\n  parameter: rcv_session\n  description: |-\n    The dashboard's HttpOnly session cookie. It is accepted wherever\n    it accepts a bearer key, which is why the browser dashboard can call `/api/v1` directly.\n    **SDKs should never use this** — it is established by `/api/auth/login`, which is outside\n    the SDK surface. A state-changing request (POST/PUT/PATCH/DELETE) made with the cookie must\n\
  \    be same-origin (`Origin` / `Sec-Fetch-Site`); a cross-site one i\n  sources:\n  - openapi/receivify-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/receivify-io/authentication/receivify-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Payments
- Crypto
- API
- Non‑custodial
- E‑commerce
- Developers
---
