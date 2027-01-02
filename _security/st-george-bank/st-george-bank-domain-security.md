---
api_specs:
- filename: st-george-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: St.George Bank Banking Account Balances API
  slug: st-george-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/st-george-bank/openapi/st-george-bank-banking-account-balances-api-openapi.yml
- filename: st-george-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: St.George Bank Banking Account Direct Debits API
  slug: st-george-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/st-george-bank/openapi/st-george-bank-banking-account-direct-debits-api-openapi.yml
- filename: st-george-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: St.George Bank Banking Account Scheduled Payments API
  slug: st-george-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/st-george-bank/openapi/st-george-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: st-george-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: St.George Bank Banking Account Transactions API
  slug: st-george-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/st-george-bank/openapi/st-george-bank-banking-account-transactions-api-openapi.yml
- filename: st-george-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: St.George Bank Banking Accounts API
  slug: st-george-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/st-george-bank/openapi/st-george-bank-banking-accounts-api-openapi.yml
- filename: st-george-bank-banking-payees-api-openapi.yml
  format: yaml
  label: St.George Bank Banking Payees API
  slug: st-george-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/st-george-bank/openapi/st-george-bank-banking-payees-api-openapi.yml
- filename: st-george-bank-banking-products-api-openapi.yml
  format: yaml
  label: St.George Bank Banking Products API
  slug: st-george-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/st-george-bank/openapi/st-george-bank-banking-products-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stgeorge.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - google
hosts:
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: www.stgeorge.com.au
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
- cert_expires: Jun 19 02:40:04 2027 GMT
  host: digital-api.stgeorge.com.au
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
name: St.George Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for St.George Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: St.George Bank
provider_slug: st-george-bank
slug: st-george-bank-domain-security
source_filename: st-george-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stgeorge.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: digital-api.stgeorge.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 02:40:04 2027 GMT\n  hsts: null\ndomains:\n- domain: stgeorge.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n \
  \ mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/st-george-bank/security/st-george-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Product Reference Data
- Westpac Group
---
