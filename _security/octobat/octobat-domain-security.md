---
api_specs:
- filename: octobat-coupons-api-openapi.yml
  format: yaml
  label: Octobat Coupons API
  slug: octobat-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octobat/openapi/octobat-coupons-api-openapi.yml
- filename: octobat-credit-notes-api-openapi.yml
  format: yaml
  label: Octobat Credit Notes API
  slug: octobat-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octobat/openapi/octobat-credit-notes-api-openapi.yml
- filename: octobat-customers-api-openapi.yml
  format: yaml
  label: Octobat Customers API
  slug: octobat-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octobat/openapi/octobat-customers-api-openapi.yml
- filename: octobat-invoices-api-openapi.yml
  format: yaml
  label: Octobat Invoices API
  slug: octobat-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octobat/openapi/octobat-invoices-api-openapi.yml
- filename: octobat-payouts-api-openapi.yml
  format: yaml
  label: Octobat Payouts API
  slug: octobat-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octobat/openapi/octobat-payouts-api-openapi.yml
- filename: octobat-products-api-openapi.yml
  format: yaml
  label: Octobat Products API
  slug: octobat-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octobat/openapi/octobat-products-api-openapi.yml
- filename: octobat-subscriptions-api-openapi.yml
  format: yaml
  label: Octobat Subscriptions API
  slug: octobat-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octobat/openapi/octobat-subscriptions-api-openapi.yml
- filename: octobat-tax-evidence-api-openapi.yml
  format: yaml
  label: Octobat Tax Evidence API
  slug: octobat-tax-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octobat/openapi/octobat-tax-evidence-api-openapi.yml
- filename: octobat-transactions-api-openapi.yml
  format: yaml
  label: Octobat Transactions API
  slug: octobat-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octobat/openapi/octobat-transactions-api-openapi.yml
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
  domain: octobat.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 12 04:27:40 2027 GMT
  host: www.octobat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 12:34:00 2027 GMT
  host: docs.octobat.com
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
- cert_expires: Jun 12 04:27:40 2027 GMT
  host: apiv2.octobat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Octobat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Octobat, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Octobat
provider_slug: octobat
slug: octobat-domain-security
source_filename: octobat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.octobat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 04:27:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.octobat.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 12:34:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apiv2.octobat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 04:27:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: octobat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/octobat/security/octobat-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Billing
- Invoicing
- Tax Compliance
- VAT
- E-Commerce
- Payments
- Fintech
---
