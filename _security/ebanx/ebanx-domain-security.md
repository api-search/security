---
api_specs:
- filename: ebanx-tokenization-api-openapi.yml
  format: yaml
  label: EBANX Tokenization API
  slug: ebanx-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ebanx/openapi/ebanx-tokenization-api-openapi.yml
- filename: ebanx-fx-api-openapi.yml
  format: yaml
  label: EBANX FX API
  slug: ebanx-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ebanx/openapi/ebanx-fx-api-openapi.yml
- filename: ebanx-notifications-asyncapi.yml
  format: yaml
  label: EBANX Payment Notifications
  slug: ebanx-notifications
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/ebanx/asyncapi/ebanx-notifications-asyncapi.yml
- filename: ebanx-paymentpage-api-openapi.yml
  format: yaml
  label: EBANX PaymentPage API
  slug: ebanx-paymentpage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ebanx/openapi/ebanx-paymentpage-api-openapi.yml
- filename: ebanx-payments-api-openapi.yml
  format: yaml
  label: EBANX Payments API
  slug: ebanx-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ebanx/openapi/ebanx-payments-api-openapi.yml
- filename: ebanx-payouts-api-openapi.yml
  format: yaml
  label: EBANX Payouts API
  slug: ebanx-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ebanx/openapi/ebanx-payouts-api-openapi.yml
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
  domain: ebanx.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ebanxpay.com
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 05:38:42 2027 GMT
  host: ebanx.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 05:38:42 2027 GMT
  host: docs.ebanx.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 06:10:07 2027 GMT
  host: api.ebanxpay.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EBANX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EBANX, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EBANX
provider_slug: ebanx
slug: ebanx-domain-security
source_filename: ebanx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ebanx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:38:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.ebanx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:38:42 2027 GMT\n  hsts: false\n- host: api.ebanxpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:10:07 2027 GMT\n  hsts: null\ndomains:\n- domain: ebanx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - google\n  - miro\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ebanxpay.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ebanx/security/ebanx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Pay-In
- Payouts
- Foreign Exchange
- Tokenization
- Latin America
- Emerging Markets
- Pix
- Boleto
- OXXO
- SPEI
- PSE
- Cross-Border
- Webhook
- Cross-Border Payments
- Billing
- Subscription
- Boleto Pix
- Credit Cards
- Marketplace
- Payment Split
- Banking as a Service
- Digital Account
- Brazil
- Fintech
- EBANX
---
