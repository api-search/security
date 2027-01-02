---
api_specs:
- filename: hume-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Hume Bank Banking Account Balances API
  slug: hume-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-bank/openapi/hume-bank-banking-account-balances-api-openapi.yml
- filename: hume-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Hume Bank Banking Account Direct Debits API
  slug: hume-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-bank/openapi/hume-bank-banking-account-direct-debits-api-openapi.yml
- filename: hume-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Hume Bank Banking Account Scheduled Payments API
  slug: hume-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-bank/openapi/hume-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: hume-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Hume Bank Banking Account Transactions API
  slug: hume-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-bank/openapi/hume-bank-banking-account-transactions-api-openapi.yml
- filename: hume-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Hume Bank Banking Accounts API
  slug: hume-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-bank/openapi/hume-bank-banking-accounts-api-openapi.yml
- filename: hume-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Hume Bank Banking Payees API
  slug: hume-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-bank/openapi/hume-bank-banking-payees-api-openapi.yml
- filename: hume-bank-banking-products-api-openapi.yml
  format: yaml
  label: Hume Bank Banking Products API
  slug: hume-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hume-bank/openapi/hume-bank-banking-products-api-openapi.yml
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
  domain: humebank.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: May 25 12:48:23 2027 GMT
  host: www.humebank.com.au
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 11:23:10 2027 GMT
  host: ibankob.humebank.com.au
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hume Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hume Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hume Bank
provider_slug: hume-bank
slug: hume-bank-domain-security
source_filename: hume-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.humebank.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 25 12:48:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: ibankob.humebank.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:23:10 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: humebank.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hume-bank/security/hume-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Mutual
- Product Reference Data
---
