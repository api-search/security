---
api_specs:
- filename: pn-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: P&N Bank Banking Account Balances API
  slug: pn-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pn-bank/openapi/pn-bank-banking-account-balances-api-openapi.yml
- filename: pn-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: P&N Bank Banking Account Direct Debits API
  slug: pn-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pn-bank/openapi/pn-bank-banking-account-direct-debits-api-openapi.yml
- filename: pn-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: P&N Bank Banking Account Scheduled Payments API
  slug: pn-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pn-bank/openapi/pn-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: pn-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: P&N Bank Banking Account Transactions API
  slug: pn-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pn-bank/openapi/pn-bank-banking-account-transactions-api-openapi.yml
- filename: pn-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: P&N Bank Banking Accounts API
  slug: pn-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pn-bank/openapi/pn-bank-banking-accounts-api-openapi.yml
- filename: pn-bank-banking-payees-api-openapi.yml
  format: yaml
  label: P&N Bank Banking Payees API
  slug: pn-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pn-bank/openapi/pn-bank-banking-payees-api-openapi.yml
- filename: pn-bank-banking-products-api-openapi.yml
  format: yaml
  label: P&N Bank Banking Products API
  slug: pn-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pn-bank/openapi/pn-bank-banking-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pnbank.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - google
hosts:
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: www.pnbank.com.au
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
- cert_expires: Feb 21 21:46:53 2027 GMT
  host: public.cdr-api.pnbank.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: P&N Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for P&N Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: P&N Bank
provider_slug: pn-bank
slug: pn-bank-domain-security
source_filename: pn-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pnbank.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public.cdr-api.pnbank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:46:53 2027 GMT\n  hsts: null\ndomains:\n- domain: pnbank.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pn-bank/security/pn-bank-domain-security.yml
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
---
