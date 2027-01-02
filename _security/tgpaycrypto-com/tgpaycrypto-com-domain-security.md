---
api_specs:
- filename: tgpaycrypto-com-app-api-openapi.yml
  format: yaml
  label: TgPay Crypto App API
  slug: tgpaycrypto-com-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-app-api-openapi.yml
- filename: tgpaycrypto-com-checks-api-openapi.yml
  format: yaml
  label: TgPay Crypto Checks API
  slug: tgpaycrypto-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-checks-api-openapi.yml
- filename: tgpaycrypto-com-exchange-api-openapi.yml
  format: yaml
  label: TgPay Crypto Exchange API
  slug: tgpaycrypto-com-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-exchange-api-openapi.yml
- filename: tgpaycrypto-com-invoices-api-openapi.yml
  format: yaml
  label: TgPay Crypto Invoices API
  slug: tgpaycrypto-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-invoices-api-openapi.yml
- filename: tgpaycrypto-com-subscriptions-api-openapi.yml
  format: yaml
  label: TgPay Crypto Subscriptions API
  slug: tgpaycrypto-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-subscriptions-api-openapi.yml
- filename: tgpaycrypto-com-transfers-api-openapi.yml
  format: yaml
  label: TgPay Crypto Transfers API
  slug: tgpaycrypto-com-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-transfers-api-openapi.yml
- filename: tgpaycrypto-com-withdrawal-links-api-openapi.yml
  format: yaml
  label: TgPay Crypto Withdrawal Links API
  slug: tgpaycrypto-com-withdrawal-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-withdrawal-links-api-openapi.yml
- filename: tgpaycrypto-com-withdrawals-api-openapi.yml
  format: yaml
  label: TgPay Crypto Withdrawals API
  slug: tgpaycrypto-com-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-withdrawals-api-openapi.yml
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
  domain: tgpaycrypto.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 02:19:02 2027 GMT
  host: tgpaycrypto.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  2 02:38:25 2027 GMT
  host: docs.tgpaycrypto.com
  hsts: false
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
- cert_expires: Feb  3 18:34:24 2027 GMT
  host: app.tgpaycrypto.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TgPay Crypto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TgPay Crypto, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TgPay Crypto
provider_slug: tgpaycrypto-com
slug: tgpaycrypto-com-domain-security
source_filename: tgpaycrypto-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tgpaycrypto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 02:19:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tgpaycrypto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 02:38:25 2027 GMT\n  hsts: false\n- host: app.tgpaycrypto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 18:34:24 2027 GMT\n  hsts: null\ndomains:\n- domain: tgpaycrypto.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tgpaycrypto-com/security/tgpaycrypto-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Wallets
- Telegram
- Payments
---
