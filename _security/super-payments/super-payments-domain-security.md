---
api_specs:
- filename: super-payments-checkout-sessions-api-openapi.yml
  format: yaml
  label: Super Payments Checkout Sessions API
  slug: super-payments-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/super-payments/openapi/super-payments-checkout-sessions-api-openapi.yml
- filename: super-payments-customer-api-openapi.yml
  format: yaml
  label: Super Payments Customer API
  slug: super-payments-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/super-payments/openapi/super-payments-customer-api-openapi.yml
- filename: super-payments-payment-links-api-openapi.yml
  format: yaml
  label: Super Payments Payment Links API
  slug: super-payments-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/super-payments/openapi/super-payments-payment-links-api-openapi.yml
- filename: super-payments-payment-methods-api-openapi.yml
  format: yaml
  label: Super Payments Payment Methods API
  slug: super-payments-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/super-payments/openapi/super-payments-payment-methods-api-openapi.yml
- filename: super-payments-payments-api-openapi.yml
  format: yaml
  label: Super Payments API
  slug: super-payments-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/super-payments/openapi/super-payments-payments-api-openapi.yml
- filename: super-payments-refunds-api-openapi.yml
  format: yaml
  label: Super Payments Refunds API
  slug: super-payments-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/super-payments/openapi/super-payments-refunds-api-openapi.yml
- filename: super-payments-rewards-api-openapi.yml
  format: yaml
  label: Super Payments Rewards API
  slug: super-payments-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/super-payments/openapi/super-payments-rewards-api-openapi.yml
- filename: super-payments-settlements-api-openapi.yml
  format: yaml
  label: Super Payments Settlements API
  slug: super-payments-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/super-payments/openapi/super-payments-settlements-api-openapi.yml
- filename: super-payments-webhooks-api-openapi.yml
  format: yaml
  label: Super Payments Webhooks API
  slug: super-payments-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/super-payments/openapi/super-payments-webhooks-api-openapi.yml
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
  domain: superpayments.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 17 00:35:59 2027 GMT
  host: www.superpayments.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 11:12:42 2027 GMT
  host: docs.superpayments.com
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
- cert_expires: Jan 15 16:16:21 2027 GMT
  host: api.superpayments.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Super Payments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Super Payments, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Super Payments
provider_slug: super-payments
slug: super-payments-domain-security
source_filename: super-payments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.superpayments.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 00:35:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.superpayments.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 11:12:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.superpayments.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 16:16:21 2027 GMT\n  hsts: null\ndomains:\n- domain: superpayments.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 6\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/super-payments/security/super-payments-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Open Banking
- Cash Rewards
- Checkout
- Fintech
- United Kingdom
- Pay by Bank
---
