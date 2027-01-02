---
api_specs:
- filename: payu-authorize-api-openapi.yml
  format: yaml
  label: PayU Authorize API
  slug: payu-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-authorize-api-openapi.yml
- filename: payu-card-installments-api-openapi.yml
  format: yaml
  label: PayU Card Installments API
  slug: payu-card-installments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-card-installments-api-openapi.yml
- filename: payu-fx-reference-api-openapi.yml
  format: yaml
  label: PayU FX-Reference API
  slug: payu-fx-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-fx-reference-api-openapi.yml
- filename: payu-marketplace-seller-api-openapi.yml
  format: yaml
  label: PayU Marketplace-Seller API
  slug: payu-marketplace-seller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-marketplace-seller-api-openapi.yml
- filename: payu-marketplace-verification-api-openapi.yml
  format: yaml
  label: PayU Marketplace-Verification API
  slug: payu-marketplace-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-marketplace-verification-api-openapi.yml
- filename: payu-mcp-api-openapi.yml
  format: yaml
  label: PayU MCP API
  slug: payu-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-mcp-api-openapi.yml
- filename: payu-order-api-openapi.yml
  format: yaml
  label: PayU Order API
  slug: payu-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-order-api-openapi.yml
- filename: payu-partner-merchant-registration-api-openapi.yml
  format: yaml
  label: PayU Partner-Merchant-Registration API
  slug: payu-partner-merchant-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-partner-merchant-registration-api-openapi.yml
- filename: payu-payment-methods-api-openapi.yml
  format: yaml
  label: PayU Payment-Methods API
  slug: payu-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-payment-methods-api-openapi.yml
- filename: payu-payout-api-openapi.yml
  format: yaml
  label: PayU Payout API
  slug: payu-payout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-payout-api-openapi.yml
- filename: payu-pf-submerchant-registration-api-openapi.yml
  format: yaml
  label: PayU PF-Submerchant-Registration API
  slug: payu-pf-submerchant-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-pf-submerchant-registration-api-openapi.yml
- filename: payu-refund-api-openapi.yml
  format: yaml
  label: PayU Refund API
  slug: payu-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-refund-api-openapi.yml
- filename: payu-shop-api-openapi.yml
  format: yaml
  label: PayU Shop API
  slug: payu-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-shop-api-openapi.yml
- filename: payu-statements-api-openapi.yml
  format: yaml
  label: PayU Statements API
  slug: payu-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-statements-api-openapi.yml
- filename: payu-token-api-openapi.yml
  format: yaml
  label: PayU Token API
  slug: payu-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payu/openapi/payu-token-api-openapi.yml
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
  domain: payu.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: payu.in
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: corporate.payu.com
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
- cert_expires: Mar  6 00:47:23 2027 GMT
  host: docs.payu.in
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
- cert_expires: Jun 10 12:40:38 2027 GMT
  host: info.payu.in
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PayU Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayU, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PayU
provider_slug: payu
slug: payu-domain-security
source_filename: payu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: corporate.payu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.payu.in\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 00:47:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: info.payu.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 12:40:38 2027 GMT\n  hsts: null\ndomains:\n- domain: payu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: payu.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/payu/security/payu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Processing
- Fintech
- Financial Services
- Subscription
- Fraud Prevention
- Checkout
- Marketplace
- Tokenization
- Emerging Markets
---
