---
api_specs:
- filename: australian-military-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Australian Military Bank Banking Account Balances API
  slug: australian-military-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-military-bank/openapi/australian-military-bank-banking-account-balances-api-openapi.yml
- filename: australian-military-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Australian Military Bank Banking Account Direct Debits API
  slug: australian-military-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-military-bank/openapi/australian-military-bank-banking-account-direct-debits-api-openapi.yml
- filename: australian-military-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Australian Military Bank Banking Account Scheduled Payments API
  slug: australian-military-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-military-bank/openapi/australian-military-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: australian-military-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Australian Military Bank Banking Account Transactions API
  slug: australian-military-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-military-bank/openapi/australian-military-bank-banking-account-transactions-api-openapi.yml
- filename: australian-military-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Australian Military Bank Banking Accounts API
  slug: australian-military-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-military-bank/openapi/australian-military-bank-banking-accounts-api-openapi.yml
- filename: australian-military-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Australian Military Bank Banking Payees API
  slug: australian-military-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-military-bank/openapi/australian-military-bank-banking-payees-api-openapi.yml
- filename: australian-military-bank-banking-products-api-openapi.yml
  format: yaml
  label: Australian Military Bank Banking Products API
  slug: australian-military-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-military-bank/openapi/australian-military-bank-banking-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: australianmilitarybank.com.au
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
hosts:
- cert_expires: Jan 21 10:03:22 2027 GMT
  host: www.australianmilitarybank.com.au
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: public.open.australianmilitarybank.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Australian Military Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Australian Military Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Australian Military Bank
provider_slug: australian-military-bank
slug: australian-military-bank-domain-security
source_filename: australian-military-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.australianmilitarybank.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 10:03:22 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: public.open.australianmilitarybank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: australianmilitarybank.com.au\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/australian-military-bank/security/australian-military-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Mutual
- Defence
---
