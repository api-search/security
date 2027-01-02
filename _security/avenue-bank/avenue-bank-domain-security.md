---
api_specs:
- filename: avenue-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Avenue Bank Banking Account Balances API
  slug: avenue-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avenue-bank/openapi/avenue-bank-banking-account-balances-api-openapi.yml
- filename: avenue-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Avenue Bank Banking Account Direct Debits API
  slug: avenue-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avenue-bank/openapi/avenue-bank-banking-account-direct-debits-api-openapi.yml
- filename: avenue-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Avenue Bank Banking Account Scheduled Payments API
  slug: avenue-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avenue-bank/openapi/avenue-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: avenue-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Avenue Bank Banking Account Transactions API
  slug: avenue-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avenue-bank/openapi/avenue-bank-banking-account-transactions-api-openapi.yml
- filename: avenue-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Avenue Bank Banking Accounts API
  slug: avenue-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avenue-bank/openapi/avenue-bank-banking-accounts-api-openapi.yml
- filename: avenue-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Avenue Bank Banking Payees API
  slug: avenue-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avenue-bank/openapi/avenue-bank-banking-payees-api-openapi.yml
- filename: avenue-bank-banking-products-api-openapi.yml
  format: yaml
  label: Avenue Bank Banking Products API
  slug: avenue-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avenue-bank/openapi/avenue-bank-banking-products-api-openapi.yml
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
  domain: avenuebank.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: www.avenuebank.com.au
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  1 00:09:30 2027 GMT
  host: api.avenuebank.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Avenue Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Avenue Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Avenue Bank
provider_slug: avenue-bank
slug: avenue-bank-domain-security
source_filename: avenue-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.avenuebank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.avenuebank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 00:09:30 2027 GMT\n  hsts: null\ndomains:\n- domain: avenuebank.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avenue-bank/security/avenue-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Data Right
- Consumer Banking
- Business Banking
- Bank Guarantees
- Australia
- ADI
---
