---
api_specs:
- filename: commonwealth-bank-accounts-api-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Accounts API
  slug: commonwealth-bank-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-accounts-api-api-openapi.yml
- filename: commonwealth-bank-balances-api-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Balances API
  slug: commonwealth-bank-balances-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-balances-api-api-openapi.yml
- filename: commonwealth-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Banking Account Balances API
  slug: commonwealth-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-banking-account-balances-api-openapi.yml
- filename: commonwealth-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Banking Account Direct Debits API
  slug: commonwealth-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-banking-account-direct-debits-api-openapi.yml
- filename: commonwealth-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Banking Account Scheduled Payments API
  slug: commonwealth-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: commonwealth-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Banking Account Transactions API
  slug: commonwealth-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-banking-account-transactions-api-openapi.yml
- filename: commonwealth-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Banking Accounts API
  slug: commonwealth-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-banking-accounts-api-openapi.yml
- filename: commonwealth-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Banking Payees API
  slug: commonwealth-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-banking-payees-api-openapi.yml
- filename: commonwealth-bank-banking-products-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Banking Products API
  slug: commonwealth-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-banking-products-api-openapi.yml
- filename: commonwealth-bank-customer-api-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Customer API
  slug: commonwealth-bank-customer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-customer-api-api-openapi.yml
- filename: commonwealth-bank-payees-api-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Payees API
  slug: commonwealth-bank-payees-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-payees-api-api-openapi.yml
- filename: commonwealth-bank-products-api-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Products API
  slug: commonwealth-bank-products-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-products-api-api-openapi.yml
- filename: commonwealth-bank-regular-payments-api-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Regular Payments API
  slug: commonwealth-bank-regular-payments-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-regular-payments-api-api-openapi.yml
- filename: commonwealth-bank-transaction-api-api-openapi.yml
  format: yaml
  label: Commonwealth Bank Transaction API
  slug: commonwealth-bank-transaction-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-bank/openapi/commonwealth-bank-transaction-api-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: commbank.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jun 25 23:59:59 2027 GMT
  host: developer.api.commbank.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: www.commbank.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 21 23:59:59 2027 GMT
  host: paymentgateway.commbank.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Commonwealth Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Commonwealth Bank, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Commonwealth Bank
provider_slug: commonwealth-bank
slug: commonwealth-bank-domain-security
source_filename: commonwealth-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.api.commbank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.commbank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: paymentgateway.commbank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: commbank.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/commonwealth-bank/security/commonwealth-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Consumer Banking
- Business Banking
- Open Banking
- CDR
- Product Reference Data
- ADI
- Australia
---
