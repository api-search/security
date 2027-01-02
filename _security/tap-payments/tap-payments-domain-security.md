---
api_specs:
- filename: tap-payments-authorize-api-openapi.yml
  format: yaml
  label: Tap Payments Authorize API
  slug: tap-payments-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tap-payments/openapi/tap-payments-authorize-api-openapi.yml
- filename: tap-payments-business-api-openapi.yml
  format: yaml
  label: Tap Payments Business API
  slug: tap-payments-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tap-payments/openapi/tap-payments-business-api-openapi.yml
- filename: tap-payments-cards-api-openapi.yml
  format: yaml
  label: Tap Payments Cards API
  slug: tap-payments-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tap-payments/openapi/tap-payments-cards-api-openapi.yml
- filename: tap-payments-charges-api-openapi.yml
  format: yaml
  label: Tap Payments Charges API
  slug: tap-payments-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tap-payments/openapi/tap-payments-charges-api-openapi.yml
- filename: tap-payments-customers-api-openapi.yml
  format: yaml
  label: Tap Payments Customers API
  slug: tap-payments-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tap-payments/openapi/tap-payments-customers-api-openapi.yml
- filename: tap-payments-invoices-api-openapi.yml
  format: yaml
  label: Tap Payments Invoices API
  slug: tap-payments-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tap-payments/openapi/tap-payments-invoices-api-openapi.yml
- filename: tap-payments-payouts-api-openapi.yml
  format: yaml
  label: Tap Payments Payouts API
  slug: tap-payments-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tap-payments/openapi/tap-payments-payouts-api-openapi.yml
- filename: tap-payments-refunds-api-openapi.yml
  format: yaml
  label: Tap Payments Refunds API
  slug: tap-payments-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tap-payments/openapi/tap-payments-refunds-api-openapi.yml
- filename: tap-payments-tokens-api-openapi.yml
  format: yaml
  label: Tap Payments Tokens API
  slug: tap-payments-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tap-payments/openapi/tap-payments-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tap.company
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: May 15 13:27:52 2027 GMT
  host: www.tap.company
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 04:05:41 2027 GMT
  host: developers.tap.company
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
- cert_expires: Jan 31 15:57:02 2027 GMT
  host: api.tap.company
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tap Payments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tap Payments, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present.'
provider_name: Tap Payments
provider_slug: tap-payments
slug: tap-payments-domain-security
source_filename: tap-payments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tap.company\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 13:27:52 2027 GMT\n  hsts: false\n- host: developers.tap.company\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:05:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tap.company\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:57:02 2027 GMT\n  hsts: null\ndomains:\n- domain: tap.company\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tap-payments/security/tap-payments-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- Payment Gateway
- MENA
- Middle East
- Online Payments
- Charges
- Cards
- KNET
- mada
- Financial Infrastructure
---
