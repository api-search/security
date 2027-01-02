---
api_specs:
- filename: komoju-barcodes-api-openapi.yml
  format: yaml
  label: KOMOJU Barcodes API
  slug: komoju-barcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komoju/openapi/komoju-barcodes-api-openapi.yml
- filename: komoju-customers-api-openapi.yml
  format: yaml
  label: KOMOJU Customers API
  slug: komoju-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komoju/openapi/komoju-customers-api-openapi.yml
- filename: komoju-events-api-openapi.yml
  format: yaml
  label: KOMOJU Events API
  slug: komoju-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komoju/openapi/komoju-events-api-openapi.yml
- filename: komoju-payment-methods-api-openapi.yml
  format: yaml
  label: KOMOJU Payment Methods API
  slug: komoju-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komoju/openapi/komoju-payment-methods-api-openapi.yml
- filename: komoju-payments-api-openapi.yml
  format: yaml
  label: KOMOJU Payments API
  slug: komoju-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komoju/openapi/komoju-payments-api-openapi.yml
- filename: komoju-sessions-api-openapi.yml
  format: yaml
  label: KOMOJU Sessions API
  slug: komoju-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komoju/openapi/komoju-sessions-api-openapi.yml
- filename: komoju-subscriptions-api-openapi.yml
  format: yaml
  label: KOMOJU Subscriptions API
  slug: komoju-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komoju/openapi/komoju-subscriptions-api-openapi.yml
- filename: komoju-tokens-api-openapi.yml
  format: yaml
  label: KOMOJU Tokens API
  slug: komoju-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/komoju/openapi/komoju-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: komoju.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
hosts:
- cert_expires: Jan 28 04:28:28 2027 GMT
  host: en.komoju.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: doc.komoju.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: komoju.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: KOMOJU Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KOMOJU, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: KOMOJU
provider_slug: komoju
slug: komoju-domain-security
source_filename: komoju-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: en.komoju.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 04:28:28 2027 GMT\n  hsts: false\n- host: doc.komoju.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: komoju.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: komoju.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/komoju/security/komoju-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Gateway
- Japan
- Konbini
- Cards
- PayPay
- Bank Transfers
- E-Money
- Checkout
- Fintech
---
