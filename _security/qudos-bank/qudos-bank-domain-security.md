---
api_specs:
- filename: qudos-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Qudos Bank Banking Account Balances API
  slug: qudos-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qudos-bank/openapi/qudos-bank-banking-account-balances-api-openapi.yml
- filename: qudos-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Qudos Bank Banking Account Direct Debits API
  slug: qudos-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qudos-bank/openapi/qudos-bank-banking-account-direct-debits-api-openapi.yml
- filename: qudos-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Qudos Bank Banking Account Scheduled Payments API
  slug: qudos-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qudos-bank/openapi/qudos-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: qudos-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Qudos Bank Banking Account Transactions API
  slug: qudos-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qudos-bank/openapi/qudos-bank-banking-account-transactions-api-openapi.yml
- filename: qudos-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Qudos Bank Banking Accounts API
  slug: qudos-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qudos-bank/openapi/qudos-bank-banking-accounts-api-openapi.yml
- filename: qudos-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Qudos Bank Banking Payees API
  slug: qudos-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qudos-bank/openapi/qudos-bank-banking-payees-api-openapi.yml
- filename: qudos-bank-banking-products-api-openapi.yml
  format: yaml
  label: Qudos Bank Banking Products API
  slug: qudos-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qudos-bank/openapi/qudos-bank-banking-products-api-openapi.yml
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
  domain: qudosbank.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 26 08:03:13 2027 GMT
  host: www.qudosbank.com.au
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
- cert_expires: Jun 19 23:59:59 2027 GMT
  host: public.cdr.qudosbank.com.au
  hsts: true
  hsts_max_age: 5184000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Qudos Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qudos Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Qudos Bank
provider_slug: qudos-bank
slug: qudos-bank-domain-security
source_filename: qudos-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qudosbank.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:03:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public.cdr.qudosbank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 5184000\ndomains:\n- domain: qudosbank.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qudos-bank/security/qudos-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Customer Owned
- Mutual Bank
- Product Reference Data
---
