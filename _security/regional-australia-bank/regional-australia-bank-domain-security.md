---
api_specs:
- filename: regional-australia-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Regional Australia Bank Banking Account Balances API
  slug: regional-australia-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regional-australia-bank/openapi/regional-australia-bank-banking-account-balances-api-openapi.yml
- filename: regional-australia-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Regional Australia Bank Banking Account Direct Debits API
  slug: regional-australia-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regional-australia-bank/openapi/regional-australia-bank-banking-account-direct-debits-api-openapi.yml
- filename: regional-australia-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Regional Australia Bank Banking Account Scheduled Payments API
  slug: regional-australia-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regional-australia-bank/openapi/regional-australia-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: regional-australia-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Regional Australia Bank Banking Account Transactions API
  slug: regional-australia-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regional-australia-bank/openapi/regional-australia-bank-banking-account-transactions-api-openapi.yml
- filename: regional-australia-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Regional Australia Bank Banking Accounts API
  slug: regional-australia-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regional-australia-bank/openapi/regional-australia-bank-banking-accounts-api-openapi.yml
- filename: regional-australia-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Regional Australia Bank Banking Payees API
  slug: regional-australia-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regional-australia-bank/openapi/regional-australia-bank-banking-payees-api-openapi.yml
- filename: regional-australia-bank-banking-products-api-openapi.yml
  format: yaml
  label: Regional Australia Bank Banking Products API
  slug: regional-australia-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regional-australia-bank/openapi/regional-australia-bank-banking-products-api-openapi.yml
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
  domain: regionalaustraliabank.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: regaustbank.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 16 19:49:46 2027 GMT
  host: www.regionalaustraliabank.com.au
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: dashboard.cdr.regionalaustraliabank.com.au
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: public-data.cdr.regaustbank.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Regional Australia Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Regional Australia Bank, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Regional Australia Bank
provider_slug: regional-australia-bank
slug: regional-australia-bank-domain-security
source_filename: regional-australia-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.regionalaustraliabank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 19:49:46 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: dashboard.cdr.regionalaustraliabank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: public-data.cdr.regaustbank.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: regionalaustraliabank.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: regaustbank.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/regional-australia-bank/security/regional-australia-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Customer Owned
- Product Reference Data
- Mutual Bank
---
