---
api_specs:
- filename: hipay-balance-api-openapi.yml
  format: yaml
  label: HiPay Balance API
  slug: hipay-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-balance-api-openapi.yml
- filename: hipay-bank-info-api-openapi.yml
  format: yaml
  label: HiPay Bank Info API
  slug: hipay-bank-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-bank-info-api-openapi.yml
- filename: hipay-captcha-generation-api-openapi.yml
  format: yaml
  label: HiPay Captcha Generation API
  slug: hipay-captcha-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-captcha-generation-api-openapi.yml
- filename: hipay-connector-api-openapi.yml
  format: yaml
  label: HiPay Connector API
  slug: hipay-connector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-connector-api-openapi.yml
- filename: hipay-constants-api-openapi.yml
  format: yaml
  label: HiPay Constants API
  slug: hipay-constants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-constants-api-openapi.yml
- filename: hipay-identification-api-openapi.yml
  format: yaml
  label: HiPay Identification API
  slug: hipay-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-identification-api-openapi.yml
- filename: hipay-invoice-api-openapi.yml
  format: yaml
  label: HiPay Invoice API
  slug: hipay-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-invoice-api-openapi.yml
- filename: hipay-maintenance-api-openapi.yml
  format: yaml
  label: HiPay Maintenance API
  slug: hipay-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-maintenance-api-openapi.yml
- filename: hipay-merchant-group-api-openapi.yml
  format: yaml
  label: HiPay Merchant Group API
  slug: hipay-merchant-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-merchant-group-api-openapi.yml
- filename: hipay-order-api-openapi.yml
  format: yaml
  label: HiPay Order API
  slug: hipay-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-order-api-openapi.yml
- filename: hipay-payments-api-openapi.yml
  format: yaml
  label: HiPay Payments API
  slug: hipay-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-payments-api-openapi.yml
- filename: hipay-routing-api-openapi.yml
  format: yaml
  label: HiPay Routing API
  slug: hipay-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-routing-api-openapi.yml
- filename: hipay-sessions-api-openapi.yml
  format: yaml
  label: HiPay Sessions API
  slug: hipay-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-sessions-api-openapi.yml
- filename: hipay-settlement-api-openapi.yml
  format: yaml
  label: HiPay Settlement API
  slug: hipay-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-settlement-api-openapi.yml
- filename: hipay-tokenization-api-openapi.yml
  format: yaml
  label: HiPay Tokenization API
  slug: hipay-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-tokenization-api-openapi.yml
- filename: hipay-transaction-api-openapi.yml
  format: yaml
  label: HiPay Transaction API
  slug: hipay-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-transaction-api-openapi.yml
- filename: hipay-transfer-api-openapi.yml
  format: yaml
  label: HiPay Transfer API
  slug: hipay-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-transfer-api-openapi.yml
- filename: hipay-ubo-api-openapi.yml
  format: yaml
  label: HiPay Ubo API
  slug: hipay-ubo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-ubo-api-openapi.yml
- filename: hipay-user-account-api-openapi.yml
  format: yaml
  label: HiPay User Account API
  slug: hipay-user-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-user-account-api-openapi.yml
- filename: hipay-withdrawal-api-openapi.yml
  format: yaml
  label: HiPay Withdrawal API
  slug: hipay-withdrawal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-withdrawal-api-openapi.yml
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
  domain: hipay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - postman
hosts:
- cert_expires: Jan 17 23:59:59 2027 GMT
  host: developer.hipay.com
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
- cert_expires: Jan 17 23:59:59 2027 GMT
  host: hipay.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 17 23:59:59 2027 GMT
  host: api-gateway.hipay.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HiPay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HiPay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HiPay
provider_slug: hipay
slug: hipay-domain-security
source_filename: hipay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.hipay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: hipay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api-gateway.hipay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: hipay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hipay/security/hipay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- Europe
- Omnichannel
- Point-of-Sale
- Fraud Prevention
- Tokenization
- Marketplace
---
