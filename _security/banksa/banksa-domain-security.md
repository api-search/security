---
api_specs:
- filename: banksa-banking-account-balances-api-openapi.yml
  format: yaml
  label: BankSA Banking Account Balances API
  slug: banksa-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banksa/openapi/banksa-banking-account-balances-api-openapi.yml
- filename: banksa-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: BankSA Banking Account Direct Debits API
  slug: banksa-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banksa/openapi/banksa-banking-account-direct-debits-api-openapi.yml
- filename: banksa-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: BankSA Banking Account Scheduled Payments API
  slug: banksa-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banksa/openapi/banksa-banking-account-scheduled-payments-api-openapi.yml
- filename: banksa-banking-account-transactions-api-openapi.yml
  format: yaml
  label: BankSA Banking Account Transactions API
  slug: banksa-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banksa/openapi/banksa-banking-account-transactions-api-openapi.yml
- filename: banksa-banking-accounts-api-openapi.yml
  format: yaml
  label: BankSA Banking Accounts API
  slug: banksa-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banksa/openapi/banksa-banking-accounts-api-openapi.yml
- filename: banksa-banking-payees-api-openapi.yml
  format: yaml
  label: BankSA Banking Payees API
  slug: banksa-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banksa/openapi/banksa-banking-payees-api-openapi.yml
- filename: banksa-banking-products-api-openapi.yml
  format: yaml
  label: BankSA Banking Products API
  slug: banksa-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banksa/openapi/banksa-banking-products-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: banksa.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: www.banksa.com.au
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 19 07:56:44 2027 GMT
  host: digital-api.banksa.com.au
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
name: BankSA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BankSA, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BankSA
provider_slug: banksa
slug: banksa-domain-security
source_filename: banksa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.banksa.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: digital-api.banksa.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 07:56:44 2027 GMT\n  hsts: null\ndomains:\n- domain: banksa.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/banksa/security/banksa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Data Right
- Consumer Banking
- Australia
- Product Reference Data
---
