---
api_specs:
- filename: toss-payments-billing-api-openapi.yml
  format: yaml
  label: Toss Payments Billing API
  slug: toss-payments-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toss-payments/openapi/toss-payments-billing-api-openapi.yml
- filename: toss-payments-cash-receipts-api-openapi.yml
  format: yaml
  label: Toss Payments Cash Receipts API
  slug: toss-payments-cash-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toss-payments/openapi/toss-payments-cash-receipts-api-openapi.yml
- filename: toss-payments-payments-api-openapi.yml
  format: yaml
  label: Toss Payments API
  slug: toss-payments-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toss-payments/openapi/toss-payments-payments-api-openapi.yml
- filename: toss-payments-payouts-api-openapi.yml
  format: yaml
  label: Toss Payments Payouts API
  slug: toss-payments-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toss-payments/openapi/toss-payments-payouts-api-openapi.yml
- filename: toss-payments-settlements-api-openapi.yml
  format: yaml
  label: Toss Payments Settlements API
  slug: toss-payments-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toss-payments/openapi/toss-payments-settlements-api-openapi.yml
- filename: toss-payments-transactions-api-openapi.yml
  format: yaml
  label: Toss Payments Transactions API
  slug: toss-payments-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toss-payments/openapi/toss-payments-transactions-api-openapi.yml
- filename: toss-payments-virtual-accounts-api-openapi.yml
  format: yaml
  label: Toss Payments Virtual Accounts API
  slug: toss-payments-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toss-payments/openapi/toss-payments-virtual-accounts-api-openapi.yml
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
  domain: tosspayments.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: www.tosspayments.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: docs.tosspayments.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: api.tosspayments.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Toss Payments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Toss Payments, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Toss Payments
provider_slug: toss-payments
slug: toss-payments-domain-security
source_filename: toss-payments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tosspayments.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: false\n- host: docs.tosspayments.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: false\n- host: api.tosspayments.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tosspayments.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toss-payments/security/toss-payments-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Payment Gateway
- South Korea
- Cards
- Easy Pay
- Virtual Accounts
- Billing
- Checkout
- Fintech
---
