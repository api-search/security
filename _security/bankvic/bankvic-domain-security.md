---
api_specs:
- filename: bankvic-banking-account-balances-api-openapi.yml
  format: yaml
  label: BankVic Banking Account Balances API
  slug: bankvic-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankvic/openapi/bankvic-banking-account-balances-api-openapi.yml
- filename: bankvic-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: BankVic Banking Account Direct Debits API
  slug: bankvic-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankvic/openapi/bankvic-banking-account-direct-debits-api-openapi.yml
- filename: bankvic-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: BankVic Banking Account Scheduled Payments API
  slug: bankvic-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankvic/openapi/bankvic-banking-account-scheduled-payments-api-openapi.yml
- filename: bankvic-banking-account-transactions-api-openapi.yml
  format: yaml
  label: BankVic Banking Account Transactions API
  slug: bankvic-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankvic/openapi/bankvic-banking-account-transactions-api-openapi.yml
- filename: bankvic-banking-accounts-api-openapi.yml
  format: yaml
  label: BankVic Banking Accounts API
  slug: bankvic-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankvic/openapi/bankvic-banking-accounts-api-openapi.yml
- filename: bankvic-banking-payees-api-openapi.yml
  format: yaml
  label: BankVic Banking Payees API
  slug: bankvic-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankvic/openapi/bankvic-banking-payees-api-openapi.yml
- filename: bankvic-banking-products-api-openapi.yml
  format: yaml
  label: BankVic Banking Products API
  slug: bankvic-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankvic/openapi/bankvic-banking-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bankvic.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - atlassian
  - microsoft
  - openai
hosts:
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: www.bankvic.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 16 23:59:59 2027 GMT
  host: ib.bankvic.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BankVic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BankVic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BankVic
provider_slug: bankvic
slug: bankvic-domain-security
source_filename: bankvic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bankvic.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ib.bankvic.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bankvic.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - atlassian\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bankvic/security/bankvic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Mutual Bank
- Product Reference Data
---
