---
api_specs:
- filename: shift4-payments-blacklist-api-openapi.yml
  format: yaml
  label: Shift4 Payments Blacklist API
  slug: shift4-payments-blacklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-blacklist-api-openapi.yml
- filename: shift4-payments-cards-api-openapi.yml
  format: yaml
  label: Shift4 Payments Cards API
  slug: shift4-payments-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-cards-api-openapi.yml
- filename: shift4-payments-charges-api-openapi.yml
  format: yaml
  label: Shift4 Payments Charges API
  slug: shift4-payments-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-charges-api-openapi.yml
- filename: shift4-payments-checkout-sessions-api-openapi.yml
  format: yaml
  label: Shift4 Payments Checkout Sessions API
  slug: shift4-payments-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-checkout-sessions-api-openapi.yml
- filename: shift4-payments-credits-api-openapi.yml
  format: yaml
  label: Shift4 Payments Credits API
  slug: shift4-payments-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-credits-api-openapi.yml
- filename: shift4-payments-customers-api-openapi.yml
  format: yaml
  label: Shift4 Payments Customers API
  slug: shift4-payments-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-customers-api-openapi.yml
- filename: shift4-payments-disputes-api-openapi.yml
  format: yaml
  label: Shift4 Payments Disputes API
  slug: shift4-payments-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-disputes-api-openapi.yml
- filename: shift4-payments-events-api-openapi.yml
  format: yaml
  label: Shift4 Payments Events API
  slug: shift4-payments-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-events-api-openapi.yml
- filename: shift4-payments-file-uploads-api-openapi.yml
  format: yaml
  label: Shift4 Payments File Uploads API
  slug: shift4-payments-file-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-file-uploads-api-openapi.yml
- filename: shift4-payments-fraud-warnings-api-openapi.yml
  format: yaml
  label: Shift4 Payments Fraud Warnings API
  slug: shift4-payments-fraud-warnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-fraud-warnings-api-openapi.yml
- filename: shift4-payments-payment-links-api-openapi.yml
  format: yaml
  label: Shift4 Payments Payment Links API
  slug: shift4-payments-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-payment-links-api-openapi.yml
- filename: shift4-payments-payment-methods-api-openapi.yml
  format: yaml
  label: Shift4 Payments Payment Methods API
  slug: shift4-payments-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-payment-methods-api-openapi.yml
- filename: shift4-payments-payouts-api-openapi.yml
  format: yaml
  label: Shift4 Payments Payouts API
  slug: shift4-payments-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-payouts-api-openapi.yml
- filename: shift4-payments-plans-api-openapi.yml
  format: yaml
  label: Shift4 Payments Plans API
  slug: shift4-payments-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-plans-api-openapi.yml
- filename: shift4-payments-refunds-api-openapi.yml
  format: yaml
  label: Shift4 Payments Refunds API
  slug: shift4-payments-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-refunds-api-openapi.yml
- filename: shift4-payments-subscriptions-api-openapi.yml
  format: yaml
  label: Shift4 Payments Subscriptions API
  slug: shift4-payments-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-subscriptions-api-openapi.yml
- filename: shift4-payments-tokens-api-openapi.yml
  format: yaml
  label: Shift4 Payments Tokens API
  slug: shift4-payments-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-tokens-api-openapi.yml
- filename: shift4-payments-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Shift4 Payments Webhook Endpoints API
  slug: shift4-payments-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shift4-payments/openapi/shift4-payments-webhook-endpoints-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shift4.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Jan 27 13:44:41 2027 GMT
  host: www.shift4.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 13:17:18 2027 GMT
  host: dev.shift4.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 04:47:28 2027 GMT
  host: api.shift4.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shift4 Payments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shift4 Payments, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Shift4 Payments
provider_slug: shift4-payments
slug: shift4-payments-domain-security
source_filename: shift4-payments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shift4.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:44:41 2027 GMT\n  hsts: null\n- host: dev.shift4.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 13:17:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.shift4.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 04:47:28 2027 GMT\n  hsts: null\ndomains:\n- domain: shift4.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shift4-payments/security/shift4-payments-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- Commerce
- Checkout
---
