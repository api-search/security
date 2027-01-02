---
api_specs:
- filename: imb-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: IMB Bank Banking Account Balances API
  slug: imb-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imb-bank/openapi/imb-bank-banking-account-balances-api-openapi.yml
- filename: imb-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: IMB Bank Banking Account Direct Debits API
  slug: imb-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imb-bank/openapi/imb-bank-banking-account-direct-debits-api-openapi.yml
- filename: imb-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: IMB Bank Banking Account Scheduled Payments API
  slug: imb-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imb-bank/openapi/imb-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: imb-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: IMB Bank Banking Account Transactions API
  slug: imb-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imb-bank/openapi/imb-bank-banking-account-transactions-api-openapi.yml
- filename: imb-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: IMB Bank Banking Accounts API
  slug: imb-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imb-bank/openapi/imb-bank-banking-accounts-api-openapi.yml
- filename: imb-bank-banking-payees-api-openapi.yml
  format: yaml
  label: IMB Bank Banking Payees API
  slug: imb-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imb-bank/openapi/imb-bank-banking-payees-api-openapi.yml
- filename: imb-bank-banking-products-api-openapi.yml
  format: yaml
  label: IMB Bank Banking Products API
  slug: imb-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imb-bank/openapi/imb-bank-banking-products-api-openapi.yml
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
  domain: imb.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - microsoft
hosts:
- cert_expires: Mar  5 16:06:46 2027 GMT
  host: www.imb.com.au
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: openbank.openbanking.imb.com.au
  hsts: true
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: IMB Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IMB Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: IMB Bank
provider_slug: imb-bank
slug: imb-bank-domain-security
source_filename: imb-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.imb.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 16:06:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: openbank.openbanking.imb.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\ndomains:\n- domain: imb.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imb-bank/security/imb-bank-domain-security.yml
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
