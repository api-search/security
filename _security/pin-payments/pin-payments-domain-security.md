---
api_specs:
- filename: pin-payments-cards-api-openapi.yml
  format: yaml
  label: Pin Payments Cards API
  slug: pin-payments-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pin-payments/openapi/pin-payments-cards-api-openapi.yml
- filename: pin-payments-charges-api-openapi.yml
  format: yaml
  label: Pin Payments Charges API
  slug: pin-payments-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pin-payments/openapi/pin-payments-charges-api-openapi.yml
- filename: pin-payments-customers-api-openapi.yml
  format: yaml
  label: Pin Payments Customers API
  slug: pin-payments-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pin-payments/openapi/pin-payments-customers-api-openapi.yml
- filename: pin-payments-refunds-api-openapi.yml
  format: yaml
  label: Pin Payments Refunds API
  slug: pin-payments-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pin-payments/openapi/pin-payments-refunds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pinpayments.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb  9 15:36:34 2027 GMT
  host: pinpayments.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: api.pinpayments.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: test-api.pinpayments.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pin Payments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pin Payments, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pin Payments
provider_slug: pin-payments
slug: pin-payments-domain-security
source_filename: pin-payments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinpayments.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:36:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.pinpayments.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: null\n- host: test-api.pinpayments.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: pinpayments.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"\
  pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pin-payments/security/pin-payments-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Cards
- Subscription
- Refunds
- Payment Gateway
- Recurring Payments
- E-Commerce
- Australia
---
