---
api_specs:
- filename: racq-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: RACQ Bank Banking Account Balances API
  slug: racq-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racq-bank/openapi/racq-bank-banking-account-balances-api-openapi.yml
- filename: racq-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: RACQ Bank Banking Account Direct Debits API
  slug: racq-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racq-bank/openapi/racq-bank-banking-account-direct-debits-api-openapi.yml
- filename: racq-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: RACQ Bank Banking Account Scheduled Payments API
  slug: racq-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racq-bank/openapi/racq-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: racq-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: RACQ Bank Banking Account Transactions API
  slug: racq-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racq-bank/openapi/racq-bank-banking-account-transactions-api-openapi.yml
- filename: racq-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: RACQ Bank Banking Accounts API
  slug: racq-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racq-bank/openapi/racq-bank-banking-accounts-api-openapi.yml
- filename: racq-bank-banking-payees-api-openapi.yml
  format: yaml
  label: RACQ Bank Banking Payees API
  slug: racq-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racq-bank/openapi/racq-bank-banking-payees-api-openapi.yml
- filename: racq-bank-banking-products-api-openapi.yml
  format: yaml
  label: RACQ Bank Banking Products API
  slug: racq-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racq-bank/openapi/racq-bank-banking-products-api-openapi.yml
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
  domain: racq.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - google
hosts:
- cert_expires: May  1 23:59:59 2027 GMT
  host: www.racq.com.au
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: cdrbank.racq.com.au
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RACQ Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RACQ Bank, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RACQ Bank
provider_slug: racq-bank
slug: racq-bank-domain-security
source_filename: racq-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.racq.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: cdrbank.racq.com.au\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: racq.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/racq-bank/security/racq-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Product Reference Data
- ADI
- Mutual
---
