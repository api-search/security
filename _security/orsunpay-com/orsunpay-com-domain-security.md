---
api_specs:
- filename: orsunpay-com-cashier-embedding-policy-api-openapi.yml
  format: yaml
  label: Orsun Pay Cashier embedding policy API
  slug: orsunpay-com-cashier-embedding-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-cashier-embedding-policy-api-openapi.yml
- filename: orsunpay-com-cashier-player-api-openapi.yml
  format: yaml
  label: Orsun Pay Cashier player API
  slug: orsunpay-com-cashier-player-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-cashier-player-api-openapi.yml
- filename: orsunpay-com-cashier-sessions-merchant-s2s-api-openapi.yml
  format: yaml
  label: Orsun Pay Cashier sessions (merchant S2S) API
  slug: orsunpay-com-cashier-sessions-merchant-s2s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-cashier-sessions-merchant-s2s-api-openapi.yml
- filename: orsunpay-com-payment-links-api-openapi.yml
  format: yaml
  label: Orsun Pay Payment links API
  slug: orsunpay-com-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-payment-links-api-openapi.yml
- filename: orsunpay-com-payments-api-openapi.yml
  format: yaml
  label: Orsun Pay Payments API
  slug: orsunpay-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-payments-api-openapi.yml
- filename: orsunpay-com-refunds-api-openapi.yml
  format: yaml
  label: Orsun Pay Refunds API
  slug: orsunpay-com-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-refunds-api-openapi.yml
- filename: orsunpay-com-transactions-api-openapi.yml
  format: yaml
  label: Orsun Pay Transactions API
  slug: orsunpay-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-transactions-api-openapi.yml
- filename: orsunpay-com-usage-billing-api-openapi.yml
  format: yaml
  label: Orsun Pay Usage billing API
  slug: orsunpay-com-usage-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-usage-billing-api-openapi.yml
- filename: orsunpay-com-webhooks-api-openapi.yml
  format: yaml
  label: Orsun Pay Webhooks API
  slug: orsunpay-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: orsunpay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 21:46:16 2027 GMT
  host: orsunpay.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 21:46:16 2027 GMT
  host: docs.orsunpay.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.orsunpay.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Orsun Pay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orsun Pay, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Orsun Pay
provider_slug: orsunpay-com
slug: orsunpay-com-domain-security
source_filename: orsunpay-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orsunpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:46:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.orsunpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:46:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.orsunpay.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: orsunpay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/orsunpay-com/security/orsunpay-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Payments
- Payment Orchestration
- Checkout
- Payment Links
- Merchant Cabinet
- iGaming
- Crypto Payments
- Donations
---
