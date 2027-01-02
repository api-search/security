---
api_specs:
- filename: bank-of-us-banking-account-balances-api-openapi.yml
  format: yaml
  label: Bank of us Banking Account Balances API
  slug: bank-of-us-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-us/openapi/bank-of-us-banking-account-balances-api-openapi.yml
- filename: bank-of-us-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Bank of us Banking Account Direct Debits API
  slug: bank-of-us-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-us/openapi/bank-of-us-banking-account-direct-debits-api-openapi.yml
- filename: bank-of-us-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Bank of us Banking Account Scheduled Payments API
  slug: bank-of-us-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-us/openapi/bank-of-us-banking-account-scheduled-payments-api-openapi.yml
- filename: bank-of-us-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Bank of us Banking Account Transactions API
  slug: bank-of-us-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-us/openapi/bank-of-us-banking-account-transactions-api-openapi.yml
- filename: bank-of-us-banking-accounts-api-openapi.yml
  format: yaml
  label: Bank of us Banking Accounts API
  slug: bank-of-us-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-us/openapi/bank-of-us-banking-accounts-api-openapi.yml
- filename: bank-of-us-banking-payees-api-openapi.yml
  format: yaml
  label: Bank of us Banking Payees API
  slug: bank-of-us-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-us/openapi/bank-of-us-banking-payees-api-openapi.yml
- filename: bank-of-us-banking-products-api-openapi.yml
  format: yaml
  label: Bank of us Banking Products API
  slug: bank-of-us-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-us/openapi/bank-of-us-banking-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bankofus.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: www.bankofus.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: bankofus.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: api.bankofus.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bank of us Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bank of us, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bank of us
provider_slug: bank-of-us
slug: bank-of-us-domain-security
source_filename: bank-of-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bankofus.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: bankofus.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bankofus.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bankofus.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bank-of-us/security/bank-of-us-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Tasmania
- Mutual
- Product Reference Data
---
