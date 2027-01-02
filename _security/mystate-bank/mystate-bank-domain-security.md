---
api_specs:
- filename: mystate-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: MyState Bank Banking Account Balances API
  slug: mystate-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mystate-bank/openapi/mystate-bank-banking-account-balances-api-openapi.yml
- filename: mystate-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: MyState Bank Banking Account Direct Debits API
  slug: mystate-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mystate-bank/openapi/mystate-bank-banking-account-direct-debits-api-openapi.yml
- filename: mystate-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: MyState Bank Banking Account Scheduled Payments API
  slug: mystate-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mystate-bank/openapi/mystate-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: mystate-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: MyState Bank Banking Account Transactions API
  slug: mystate-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mystate-bank/openapi/mystate-bank-banking-account-transactions-api-openapi.yml
- filename: mystate-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: MyState Bank Banking Accounts API
  slug: mystate-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mystate-bank/openapi/mystate-bank-banking-accounts-api-openapi.yml
- filename: mystate-bank-banking-payees-api-openapi.yml
  format: yaml
  label: MyState Bank Banking Payees API
  slug: mystate-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mystate-bank/openapi/mystate-bank-banking-payees-api-openapi.yml
- filename: mystate-bank-banking-products-api-openapi.yml
  format: yaml
  label: MyState Bank Banking Products API
  slug: mystate-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mystate-bank/openapi/mystate-bank-banking-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mystate.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jun 12 07:26:11 2027 GMT
  host: www.mystate.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 12 07:26:11 2027 GMT
  host: mystate.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: public.cdr.mystate.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MyState Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyState Bank, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MyState Bank
provider_slug: mystate-bank
slug: mystate-bank-domain-security
source_filename: mystate-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mystate.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 07:26:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mystate.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 07:26:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public.cdr.mystate.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: mystate.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mystate-bank/security/mystate-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Data Right
- Consumer Banking
- Australia
- Product Reference Data
---
