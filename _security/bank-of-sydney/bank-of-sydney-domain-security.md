---
api_specs:
- filename: bank-of-sydney-banking-account-balances-api-openapi.yml
  format: yaml
  label: Bank of Sydney Banking Account Balances API
  slug: bank-of-sydney-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-sydney/openapi/bank-of-sydney-banking-account-balances-api-openapi.yml
- filename: bank-of-sydney-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Bank of Sydney Banking Account Direct Debits API
  slug: bank-of-sydney-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-sydney/openapi/bank-of-sydney-banking-account-direct-debits-api-openapi.yml
- filename: bank-of-sydney-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Bank of Sydney Banking Account Scheduled Payments API
  slug: bank-of-sydney-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-sydney/openapi/bank-of-sydney-banking-account-scheduled-payments-api-openapi.yml
- filename: bank-of-sydney-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Bank of Sydney Banking Account Transactions API
  slug: bank-of-sydney-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-sydney/openapi/bank-of-sydney-banking-account-transactions-api-openapi.yml
- filename: bank-of-sydney-banking-accounts-api-openapi.yml
  format: yaml
  label: Bank of Sydney Banking Accounts API
  slug: bank-of-sydney-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-sydney/openapi/bank-of-sydney-banking-accounts-api-openapi.yml
- filename: bank-of-sydney-banking-payees-api-openapi.yml
  format: yaml
  label: Bank of Sydney Banking Payees API
  slug: bank-of-sydney-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-sydney/openapi/bank-of-sydney-banking-payees-api-openapi.yml
- filename: bank-of-sydney-banking-products-api-openapi.yml
  format: yaml
  label: Bank of Sydney Banking Products API
  slug: bank-of-sydney-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-sydney/openapi/bank-of-sydney-banking-products-api-openapi.yml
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
  domain: banksyd.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Jun  8 23:59:59 2027 GMT
  host: www.banksyd.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: openbank.api.banksyd.com.au
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Bank of Sydney Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bank of Sydney, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bank of Sydney
provider_slug: bank-of-sydney
slug: bank-of-sydney-domain-security
source_filename: bank-of-sydney-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.banksyd.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 23:59:59 2027 GMT\n  hsts: null\n- host: openbank.api.banksyd.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: banksyd.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bank-of-sydney/security/bank-of-sydney-domain-security.yml
summary_line: TLSv1.3 · DMARC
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
