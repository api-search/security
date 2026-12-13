---
api_specs:
- filename: paymob-accounts-api-openapi.yml
  format: yaml
  label: Paymob Accounts API
  slug: paymob-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymob/openapi/paymob-accounts-api-openapi.yml
- filename: paymob-capture-api-openapi.yml
  format: yaml
  label: Paymob Capture API
  slug: paymob-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymob/openapi/paymob-capture-api-openapi.yml
- filename: paymob-disbursement-api-openapi.yml
  format: yaml
  label: Paymob Disbursement API
  slug: paymob-disbursement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymob/openapi/paymob-disbursement-api-openapi.yml
- filename: paymob-orders-api-openapi.yml
  format: yaml
  label: Paymob Orders API
  slug: paymob-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymob/openapi/paymob-orders-api-openapi.yml
- filename: paymob-payment-keys-api-openapi.yml
  format: yaml
  label: Paymob Payment Keys API
  slug: paymob-payment-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymob/openapi/paymob-payment-keys-api-openapi.yml
- filename: paymob-payment-links-api-openapi.yml
  format: yaml
  label: Paymob Payment Links API
  slug: paymob-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymob/openapi/paymob-payment-links-api-openapi.yml
- filename: paymob-payments-api-openapi.yml
  format: yaml
  label: Paymob Payments API
  slug: paymob-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymob/openapi/paymob-payments-api-openapi.yml
- filename: paymob-transactions-api-openapi.yml
  format: yaml
  label: Paymob Transactions API
  slug: paymob-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymob/openapi/paymob-transactions-api-openapi.yml
- filename: paymob-authentication-api-openapi.yml
  format: yaml
  label: Paymob Authentication API
  slug: paymob-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymob/openapi/paymob-authentication-api-openapi.yml
- filename: paymob-top-up-api-openapi.yml
  format: yaml
  label: Paymob Top Up API
  slug: paymob-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymob/openapi/paymob-top-up-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: paymob.com
  spf: true
hosts:
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: www.paymob.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: paymob.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  5 15:06:07 2027 GMT
  host: developers.paymob.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Paymob Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paymob, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Paymob
provider_slug: paymob
slug: paymob-domain-security
source_filename: paymob-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paymob.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: paymob.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.paymob.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 15:06:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: paymob.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paymob/security/paymob-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Gateway
- Fintech
- MENA
- MENAP
- Egypt
- Saudi Arabia
- United Arab Emirates
- Pakistan
- Oman
- Card Payments
- Mobile Wallets
- Buy Now Pay Later
- Payouts
- Subscription
---
