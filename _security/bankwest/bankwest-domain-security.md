---
api_specs:
- filename: bankwest-banking-account-balances-api-openapi.yml
  format: yaml
  label: Bankwest Banking Account Balances API
  slug: bankwest-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankwest/openapi/bankwest-banking-account-balances-api-openapi.yml
- filename: bankwest-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Bankwest Banking Account Direct Debits API
  slug: bankwest-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankwest/openapi/bankwest-banking-account-direct-debits-api-openapi.yml
- filename: bankwest-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Bankwest Banking Account Scheduled Payments API
  slug: bankwest-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankwest/openapi/bankwest-banking-account-scheduled-payments-api-openapi.yml
- filename: bankwest-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Bankwest Banking Account Transactions API
  slug: bankwest-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankwest/openapi/bankwest-banking-account-transactions-api-openapi.yml
- filename: bankwest-banking-accounts-api-openapi.yml
  format: yaml
  label: Bankwest Banking Accounts API
  slug: bankwest-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankwest/openapi/bankwest-banking-accounts-api-openapi.yml
- filename: bankwest-banking-payees-api-openapi.yml
  format: yaml
  label: Bankwest Banking Payees API
  slug: bankwest-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankwest/openapi/bankwest-banking-payees-api-openapi.yml
- filename: bankwest-banking-products-api-openapi.yml
  format: yaml
  label: Bankwest Banking Products API
  slug: bankwest-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankwest/openapi/bankwest-banking-products-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bankwest.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - microsoft
  - openai
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.bankwest.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 23:59:59 2027 GMT
  host: open-api.bankwest.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bankwest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bankwest, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bankwest
provider_slug: bankwest
slug: bankwest-domain-security
source_filename: bankwest-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bankwest.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: open-api.bankwest.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bankwest.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bankwest/security/bankwest-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Product Reference Data
- Digital Bank
---
