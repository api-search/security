---
api_specs:
- filename: pinch-payments-connect-api-openapi.yml
  format: yaml
  label: Pinch Payments Connect API
  slug: pinch-payments-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-connect-api-openapi.yml
- filename: pinch-payments-contacts-api-openapi.yml
  format: yaml
  label: Pinch Payments Contacts API
  slug: pinch-payments-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-contacts-api-openapi.yml
- filename: pinch-payments-events-api-openapi.yml
  format: yaml
  label: Pinch Payments Events API
  slug: pinch-payments-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-events-api-openapi.yml
- filename: pinch-payments-fees-api-openapi.yml
  format: yaml
  label: Pinch Payments Fees API
  slug: pinch-payments-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-fees-api-openapi.yml
- filename: pinch-payments-health-api-openapi.yml
  format: yaml
  label: Pinch Payments Health API
  slug: pinch-payments-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-health-api-openapi.yml
- filename: pinch-payments-merchant-financial-data-api-openapi.yml
  format: yaml
  label: Pinch Payments Merchant Financial Data API
  slug: pinch-payments-merchant-financial-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-merchant-financial-data-api-openapi.yml
- filename: pinch-payments-merchants-api-openapi.yml
  format: yaml
  label: Pinch Payments Merchants API
  slug: pinch-payments-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-merchants-api-openapi.yml
- filename: pinch-payments-payers-api-openapi.yml
  format: yaml
  label: Pinch Payments Payers API
  slug: pinch-payments-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-payers-api-openapi.yml
- filename: pinch-payments-payment-links-api-openapi.yml
  format: yaml
  label: Pinch Payments Payment Links API
  slug: pinch-payments-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-payment-links-api-openapi.yml
- filename: pinch-payments-payments-api-openapi.yml
  format: yaml
  label: Pinch Payments API
  slug: pinch-payments-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-payments-api-openapi.yml
- filename: pinch-payments-plans-api-openapi.yml
  format: yaml
  label: Pinch Payments Plans API
  slug: pinch-payments-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-plans-api-openapi.yml
- filename: pinch-payments-refund-api-openapi.yml
  format: yaml
  label: Pinch Payments Refund API
  slug: pinch-payments-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-refund-api-openapi.yml
- filename: pinch-payments-refunds-api-openapi.yml
  format: yaml
  label: Pinch Payments Refunds API
  slug: pinch-payments-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-refunds-api-openapi.yml
- filename: pinch-payments-subscriptions-api-openapi.yml
  format: yaml
  label: Pinch Payments Subscriptions API
  slug: pinch-payments-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-subscriptions-api-openapi.yml
- filename: pinch-payments-tokens-api-openapi.yml
  format: yaml
  label: Pinch Payments Tokens API
  slug: pinch-payments-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-tokens-api-openapi.yml
- filename: pinch-payments-transfers-api-openapi.yml
  format: yaml
  label: Pinch Payments Transfers API
  slug: pinch-payments-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-transfers-api-openapi.yml
- filename: pinch-payments-webhooks-api-openapi.yml
  format: yaml
  label: Pinch Payments Webhooks API
  slug: pinch-payments-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-payments/openapi/pinch-payments-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getpinch.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 25 08:29:36 2027 GMT
  host: getpinch.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 12:07:25 2027 GMT
  host: docs.getpinch.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: api.getpinch.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pinch Payments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pinch Payments, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pinch Payments
provider_slug: pinch-payments
slug: pinch-payments-domain-security
source_filename: pinch-payments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getpinch.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:29:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.getpinch.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:07:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.getpinch.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: getpinch.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinch-payments/security/pinch-payments-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Australia
- Payment Gateway
- Payment Processing
- Direct Debit
- Card Payments
- Subscription
- Billing
- Payment Facilitator
- Account-to-Account
- New Zealand
---
