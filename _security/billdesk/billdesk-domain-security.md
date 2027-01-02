---
api_specs:
- filename: billdesk-authentication-api-openapi.yml
  format: yaml
  label: BillDesk Authentication API
  slug: billdesk-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdesk/openapi/billdesk-authentication-api-openapi.yml
- filename: billdesk-card-account-api-openapi.yml
  format: yaml
  label: BillDesk Card Account API
  slug: billdesk-card-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdesk/openapi/billdesk-card-account-api-openapi.yml
- filename: billdesk-guest-checkout-altid-api-openapi.yml
  format: yaml
  label: BillDesk Guest Checkout (AltID) API
  slug: billdesk-guest-checkout-altid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdesk/openapi/billdesk-guest-checkout-altid-api-openapi.yml
- filename: billdesk-invoice-api-openapi.yml
  format: yaml
  label: BillDesk Invoice API
  slug: billdesk-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdesk/openapi/billdesk-invoice-api-openapi.yml
- filename: billdesk-mandate-api-openapi.yml
  format: yaml
  label: BillDesk Mandate API
  slug: billdesk-mandate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdesk/openapi/billdesk-mandate-api-openapi.yml
- filename: billdesk-order-api-openapi.yml
  format: yaml
  label: BillDesk Order API
  slug: billdesk-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdesk/openapi/billdesk-order-api-openapi.yml
- filename: billdesk-payment-links-api-openapi.yml
  format: yaml
  label: BillDesk Payment Links API
  slug: billdesk-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdesk/openapi/billdesk-payment-links-api-openapi.yml
- filename: billdesk-penny-drop-api-openapi.yml
  format: yaml
  label: BillDesk Penny Drop API
  slug: billdesk-penny-drop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdesk/openapi/billdesk-penny-drop-api-openapi.yml
- filename: billdesk-refund-api-openapi.yml
  format: yaml
  label: BillDesk Refund API
  slug: billdesk-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdesk/openapi/billdesk-refund-api-openapi.yml
- filename: billdesk-settlement-api-openapi.yml
  format: yaml
  label: BillDesk Settlement API
  slug: billdesk-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdesk/openapi/billdesk-settlement-api-openapi.yml
- filename: billdesk-transaction-api-openapi.yml
  format: yaml
  label: BillDesk Transaction API
  slug: billdesk-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdesk/openapi/billdesk-transaction-api-openapi.yml
- filename: billdesk-validate-vpa-api-openapi.yml
  format: yaml
  label: BillDesk Validate VPA API
  slug: billdesk-validate-vpa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdesk/openapi/billdesk-validate-vpa-api-openapi.yml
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
  dnssec_validated: false
  domain: billdesk.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: billdesk.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: www.billdesk.com
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  4 10:07:56 2027 GMT
  host: docs.billdesk.io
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
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: api.billdesk.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BillDesk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BillDesk, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: BillDesk
provider_slug: billdesk
slug: billdesk-domain-security
source_filename: billdesk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.billdesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: docs.billdesk.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:07:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.billdesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: billdesk.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: billdesk.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/billdesk/security/billdesk-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Payments
- India
- Payment Gateway
- UPI
- Recurring Payments
- Mandates
- Net Banking
- Bill Payments
- Fintech
---
