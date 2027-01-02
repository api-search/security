---
api_specs:
- filename: midtrans-card-tokenization-api-openapi.yml
  format: yaml
  label: Midtrans Card Tokenization API
  slug: midtrans-card-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midtrans/openapi/midtrans-card-tokenization-api-openapi.yml
- filename: midtrans-core-api-api-openapi.yml
  format: yaml
  label: Midtrans Core API
  slug: midtrans-core-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midtrans/openapi/midtrans-core-api-api-openapi.yml
- filename: midtrans-gopay-tokenization-api-openapi.yml
  format: yaml
  label: Midtrans GoPay Tokenization API
  slug: midtrans-gopay-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midtrans/openapi/midtrans-gopay-tokenization-api-openapi.yml
- filename: midtrans-iris-disbursement-api-openapi.yml
  format: yaml
  label: Midtrans Iris Disbursement API
  slug: midtrans-iris-disbursement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midtrans/openapi/midtrans-iris-disbursement-api-openapi.yml
- filename: midtrans-payment-link-api-openapi.yml
  format: yaml
  label: Midtrans Payment Link API
  slug: midtrans-payment-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midtrans/openapi/midtrans-payment-link-api-openapi.yml
- filename: midtrans-snap-api-openapi.yml
  format: yaml
  label: Midtrans Snap API
  slug: midtrans-snap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midtrans/openapi/midtrans-snap-api-openapi.yml
- filename: midtrans-subscription-api-openapi.yml
  format: yaml
  label: Midtrans Subscription API
  slug: midtrans-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midtrans/openapi/midtrans-subscription-api-openapi.yml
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
  domain: midtrans.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 04:27:52 2027 GMT
  host: midtrans.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 17:49:13 2027 GMT
  host: docs.midtrans.com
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
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: app.midtrans.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Midtrans Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Midtrans, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Midtrans
provider_slug: midtrans
slug: midtrans-domain-security
source_filename: midtrans-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: midtrans.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 04:27:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.midtrans.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:49:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.midtrans.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: midtrans.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/midtrans/security/midtrans-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Gateway
- Indonesia
- Southeast Asia
- Snap
- Digital Wallet
- Virtual Accounts
- Cards
- Bank Transfers
- Fintech
---
