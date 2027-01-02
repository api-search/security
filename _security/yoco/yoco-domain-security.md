---
api_specs:
- filename: yoco-checkout-api-openapi.yml
  format: yaml
  label: Yoco Checkout API
  slug: yoco-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoco/openapi/yoco-checkout-api-openapi.yml
- filename: yoco-payment-links-api-openapi.yml
  format: yaml
  label: Yoco Payment Links API
  slug: yoco-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoco/openapi/yoco-payment-links-api-openapi.yml
- filename: yoco-payments-api-openapi.yml
  format: yaml
  label: Yoco Payments API
  slug: yoco-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoco/openapi/yoco-payments-api-openapi.yml
- filename: yoco-refunds-api-openapi.yml
  format: yaml
  label: Yoco Refunds API
  slug: yoco-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoco/openapi/yoco-refunds-api-openapi.yml
- filename: yoco-webhooks-api-openapi.yml
  format: yaml
  label: Yoco Webhooks API
  slug: yoco-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoco/openapi/yoco-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yoco.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - notion
hosts:
- cert_expires: Feb 10 23:42:18 2027 GMT
  host: www.yoco.com
  hsts: true
  hsts_max_age: 1800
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
- cert_expires: Feb  8 10:06:44 2027 GMT
  host: developer.yoco.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 10 23:42:18 2027 GMT
  host: payments.yoco.com
  hsts: true
  hsts_max_age: 1800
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
name: Yoco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yoco, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Yoco
provider_slug: yoco
slug: yoco-domain-security
source_filename: yoco-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.yoco.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:42:18 2027 GMT\n  hsts: true\n  hsts_max_age: 1800\n- host: developer.yoco.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:06:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: payments.yoco.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:42:18 2027 GMT\n  hsts: true\n  hsts_max_age: 1800\ndomains:\n- domain: yoco.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\
  \n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yoco/security/yoco-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- Payment Gateway
- Card Payments
- South Africa
- Online Payments
- Checkout
- Point-of-Sale
- Small Business
- Financial Infrastructure
---
