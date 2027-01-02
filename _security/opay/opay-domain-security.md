---
api_specs:
- filename: opay-cashier-api-openapi.yml
  format: yaml
  label: OPay Cashier API
  slug: opay-cashier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opay/openapi/opay-cashier-api-openapi.yml
- filename: opay-payments-api-openapi.yml
  format: yaml
  label: OPay Payments API
  slug: opay-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opay/openapi/opay-payments-api-openapi.yml
- filename: opay-refunds-api-openapi.yml
  format: yaml
  label: OPay Refunds API
  slug: opay-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opay/openapi/opay-refunds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opayweb.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opaycheckout.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: www.opayweb.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: documentation.opaycheckout.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: liveapi.opaycheckout.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OPay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OPay, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: OPay
provider_slug: opay
slug: opay-domain-security
source_filename: opay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opayweb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: false\n- host: documentation.opaycheckout.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: false\n- host: liveapi.opaycheckout.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: opayweb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: opaycheckout.com\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opay/security/opay-domain-security.yml
summary_line: TLSv1.3
tags:
- Payments
- Mobile Money
- Fintech
- Super App
- Nigeria
- Africa
- Wallets
- Savings
- Buy Now Pay Later
- Bank Transfers
- Card Payments
- USSD
- Agent Banking
- Point-of-Sale
- Bill Payments
- Airtime
- Cashier
- Checkout
- Merchant Acquiring
---
