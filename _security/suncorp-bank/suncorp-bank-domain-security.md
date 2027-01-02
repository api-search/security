---
api_specs:
- filename: suncorp-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Suncorp Bank Banking Account Balances API
  slug: suncorp-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suncorp-bank/openapi/suncorp-bank-banking-account-balances-api-openapi.yml
- filename: suncorp-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Suncorp Bank Banking Account Direct Debits API
  slug: suncorp-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suncorp-bank/openapi/suncorp-bank-banking-account-direct-debits-api-openapi.yml
- filename: suncorp-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Suncorp Bank Banking Account Scheduled Payments API
  slug: suncorp-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suncorp-bank/openapi/suncorp-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: suncorp-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Suncorp Bank Banking Account Transactions API
  slug: suncorp-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suncorp-bank/openapi/suncorp-bank-banking-account-transactions-api-openapi.yml
- filename: suncorp-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Suncorp Bank Banking Accounts API
  slug: suncorp-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suncorp-bank/openapi/suncorp-bank-banking-accounts-api-openapi.yml
- filename: suncorp-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Suncorp Bank Banking Payees API
  slug: suncorp-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suncorp-bank/openapi/suncorp-bank-banking-payees-api-openapi.yml
- filename: suncorp-bank-banking-products-api-openapi.yml
  format: yaml
  label: Suncorp Bank Banking Products API
  slug: suncorp-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suncorp-bank/openapi/suncorp-bank-banking-products-api-openapi.yml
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
  domain: suncorpbank.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - globalsign
  - google
  - microsoft
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mastercard.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - openai
  - postman
  - slack
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.suncorpbank.com.au
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: suncorp.gateway.mastercard.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: id-ob.suncorpbank.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Suncorp Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Suncorp Bank, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Suncorp Bank
provider_slug: suncorp-bank
slug: suncorp-bank-domain-security
source_filename: suncorp-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.suncorpbank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: suncorp.gateway.mastercard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\n- host: id-ob.suncorpbank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: suncorpbank.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: mastercard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - openai\n  - postman\n  - slack\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suncorp-bank/security/suncorp-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Product Reference Data
- Consumer Data Right
---
