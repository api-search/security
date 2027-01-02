---
api_specs:
- filename: auswide-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Auswide Bank Banking Account Balances API
  slug: auswide-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auswide-bank/openapi/auswide-bank-banking-account-balances-api-openapi.yml
- filename: auswide-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Auswide Bank Banking Account Direct Debits API
  slug: auswide-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auswide-bank/openapi/auswide-bank-banking-account-direct-debits-api-openapi.yml
- filename: auswide-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Auswide Bank Banking Account Scheduled Payments API
  slug: auswide-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auswide-bank/openapi/auswide-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: auswide-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Auswide Bank Banking Account Transactions API
  slug: auswide-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auswide-bank/openapi/auswide-bank-banking-account-transactions-api-openapi.yml
- filename: auswide-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Auswide Bank Banking Accounts API
  slug: auswide-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auswide-bank/openapi/auswide-bank-banking-accounts-api-openapi.yml
- filename: auswide-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Auswide Bank Banking Payees API
  slug: auswide-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auswide-bank/openapi/auswide-bank-banking-payees-api-openapi.yml
- filename: auswide-bank-banking-products-api-openapi.yml
  format: yaml
  label: Auswide Bank Banking Products API
  slug: auswide-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auswide-bank/openapi/auswide-bank-banking-products-api-openapi.yml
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
  domain: auswidebank.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - microsoft
hosts:
- cert_expires: May 28 23:59:59 2027 GMT
  host: www.auswidebank.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan  6 23:59:59 2027 GMT
  host: api.auswidebank.com.au
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Auswide Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Auswide Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Auswide Bank
provider_slug: auswide-bank
slug: auswide-bank-domain-security
source_filename: auswide-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.auswidebank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.auswidebank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  6 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: auswidebank.com.au\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/auswide-bank/security/auswide-bank-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Product Reference Data
- ADI
---
