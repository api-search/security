---
api_specs:
- filename: S1a32n38
  format: yaml
  label: NOWPayments Mass Payouts API
  slug: nowpayments-mass-payouts-api
  spec_type: Postman
  url: https://documenter.getpostman.com/view/7907941/S1a32n38
- filename: now-payments-authentication-api-openapi.yml
  format: yaml
  label: NOWPayments Authentication API
  slug: now-payments-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/now-payments/openapi/now-payments-authentication-api-openapi.yml
- filename: now-payments-currencies-api-openapi.yml
  format: yaml
  label: NOWPayments Currencies API
  slug: now-payments-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/now-payments/openapi/now-payments-currencies-api-openapi.yml
- filename: now-payments-estimates-api-openapi.yml
  format: yaml
  label: NOWPayments Estimates API
  slug: now-payments-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/now-payments/openapi/now-payments-estimates-api-openapi.yml
- filename: now-payments-invoices-api-openapi.yml
  format: yaml
  label: NOWPayments Invoices API
  slug: now-payments-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/now-payments/openapi/now-payments-invoices-api-openapi.yml
- filename: now-payments-payments-api-openapi.yml
  format: yaml
  label: NOWPayments Payments API
  slug: now-payments-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/now-payments/openapi/now-payments-payments-api-openapi.yml
- filename: now-payments-payouts-api-openapi.yml
  format: yaml
  label: NOWPayments Payouts API
  slug: now-payments-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/now-payments/openapi/now-payments-payouts-api-openapi.yml
- filename: now-payments-status-api-openapi.yml
  format: yaml
  label: NOWPayments Status API
  slug: now-payments-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/now-payments/openapi/now-payments-status-api-openapi.yml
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
  domain: nowpayments.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 23:17:30 2027 GMT
  host: nowpayments.io
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 23:17:30 2027 GMT
  host: api.nowpayments.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.sandbox.nowpayments.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NOWPayments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NOWPayments, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NOWPayments
provider_slug: now-payments
slug: now-payments-domain-security
source_filename: now-payments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nowpayments.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:17:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.nowpayments.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:17:30 2027 GMT\n  hsts: null\n- host: api.sandbox.nowpayments.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: nowpayments.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/now-payments/security/now-payments-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Crypto Payments
- Cryptocurrency
- Payment Gateway
- Invoicing
- Subscription
- Mass Payouts
- Bitcoin
- Ethereum
---
