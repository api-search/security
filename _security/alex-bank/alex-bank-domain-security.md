---
api_specs:
- filename: alex-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Alex Bank Banking Account Balances API
  slug: alex-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alex-bank/openapi/alex-bank-banking-account-balances-api-openapi.yml
- filename: alex-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Alex Bank Banking Account Direct Debits API
  slug: alex-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alex-bank/openapi/alex-bank-banking-account-direct-debits-api-openapi.yml
- filename: alex-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Alex Bank Banking Account Scheduled Payments API
  slug: alex-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alex-bank/openapi/alex-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: alex-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Alex Bank Banking Account Transactions API
  slug: alex-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alex-bank/openapi/alex-bank-banking-account-transactions-api-openapi.yml
- filename: alex-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Alex Bank Banking Accounts API
  slug: alex-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alex-bank/openapi/alex-bank-banking-accounts-api-openapi.yml
- filename: alex-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Alex Bank Banking Payees API
  slug: alex-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alex-bank/openapi/alex-bank-banking-payees-api-openapi.yml
- filename: alex-bank-banking-products-api-openapi.yml
  format: yaml
  label: Alex Bank Banking Products API
  slug: alex-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alex-bank/openapi/alex-bank-banking-products-api-openapi.yml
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
  dnssec_validated: true
  domain: alex.bank
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alex.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar 10 20:36:15 2027 GMT
  host: www.alex.bank
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 16:42:54 2027 GMT
  host: public.cdr.alex.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Alex Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alex Bank, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Alex Bank
provider_slug: alex-bank
slug: alex-bank-domain-security
source_filename: alex-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.alex.bank\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 20:36:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public.cdr.alex.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 16:42:54 2027 GMT\n  hsts: null\ndomains:\n- domain: alex.bank\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: alex.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n\
  \  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alex-bank/security/alex-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Data Right
- Consumer Banking
- Australia
- Digital Bank
- Product Reference Data
---
