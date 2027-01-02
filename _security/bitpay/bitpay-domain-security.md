---
api_specs:
- filename: bitpay-bills-api-openapi.yml
  format: yaml
  label: BitPay Bills API
  slug: bitpay-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-bills-api-openapi.yml
- filename: bitpay-payouts-api-openapi.yml
  format: yaml
  label: BitPay Payouts API
  slug: bitpay-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-payouts-api-openapi.yml
- filename: bitpay-refunds-api-openapi.yml
  format: yaml
  label: BitPay Refunds API
  slug: bitpay-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-refunds-api-openapi.yml
- filename: bitpay-settlements-api-openapi.yml
  format: yaml
  label: BitPay Settlements API
  slug: bitpay-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-settlements-api-openapi.yml
- filename: bitpay-rates-api-openapi.yml
  format: yaml
  label: BitPay Rates API
  slug: bitpay-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-rates-api-openapi.yml
- filename: bitpay-ledgers-api-openapi.yml
  format: yaml
  label: BitPay Ledgers API
  slug: bitpay-ledgers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-ledgers-api-openapi.yml
- filename: bitpay-bills-api-openapi.yml
  format: yaml
  label: BitPay Bills API
  slug: bitpay-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-bills-api-openapi.yml
- filename: bitpay-invoices-api-openapi.yml
  format: yaml
  label: BitPay Invoices API
  slug: bitpay-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-invoices-api-openapi.yml
- filename: bitpay-ledgers-api-openapi.yml
  format: yaml
  label: BitPay Ledgers API
  slug: bitpay-ledgers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-ledgers-api-openapi.yml
- filename: bitpay-payouts-api-openapi.yml
  format: yaml
  label: BitPay Payouts API
  slug: bitpay-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-payouts-api-openapi.yml
- filename: bitpay-rates-api-openapi.yml
  format: yaml
  label: BitPay Rates API
  slug: bitpay-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-rates-api-openapi.yml
- filename: bitpay-refunds-api-openapi.yml
  format: yaml
  label: BitPay Refunds API
  slug: bitpay-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-refunds-api-openapi.yml
- filename: bitpay-settlements-api-openapi.yml
  format: yaml
  label: BitPay Settlements API
  slug: bitpay-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpay/openapi/bitpay-settlements-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bitpay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - openai
hosts:
- cert_expires: Feb  1 21:44:53 2027 GMT
  host: www.bitpay.com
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
- cert_expires: Mar 16 16:47:41 2027 GMT
  host: developer.bitpay.com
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
- cert_expires: Feb  1 21:44:53 2027 GMT
  host: test.bitpay.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BitPay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BitPay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: BitPay
provider_slug: bitpay
slug: bitpay-domain-security
source_filename: bitpay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bitpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:44:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.bitpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 16:47:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: test.bitpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:44:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bitpay.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf:\
  \ true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitpay/security/bitpay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Payments
- Bitcoin
- Blockchain
- Invoices
- Payouts
- Settlement
---
