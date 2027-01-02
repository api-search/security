---
api_specs:
- filename: global-payments-disputes-api-openapi.yml
  format: yaml
  label: Global Payments Disputes API
  slug: global-payments-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/global-payments/openapi/global-payments-disputes-api-openapi.yml
- filename: global-payments-payment-methods-api-openapi.yml
  format: yaml
  label: Global Payments Payment Methods API
  slug: global-payments-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/global-payments/openapi/global-payments-payment-methods-api-openapi.yml
- filename: global-payments-settlements-api-openapi.yml
  format: yaml
  label: Global Payments Settlements API
  slug: global-payments-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/global-payments/openapi/global-payments-settlements-api-openapi.yml
- filename: global-payments-transactions-api-openapi.yml
  format: yaml
  label: Global Payments Transactions API
  slug: global-payments-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/global-payments/openapi/global-payments-transactions-api-openapi.yml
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
  domain: globalpayments.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: globalpaymentsintegrated.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: developer.globalpayments.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: www.globalpayments.com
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
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: developer.globalpaymentsintegrated.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Global Payments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Global Payments, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Global Payments
provider_slug: global-payments
slug: global-payments-domain-security
source_filename: global-payments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.globalpayments.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.globalpayments.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: null\n- host: developer.globalpaymentsintegrated.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: globalpayments.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 4\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: globalpaymentsintegrated.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/global-payments/security/global-payments-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Payment Processing
- Payment Technology
- Payments
- Point-of-Sale
- Fortune 1000
---
