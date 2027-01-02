---
api_specs:
- filename: gateway-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Gateway Bank Banking Account Balances API
  slug: gateway-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gateway-bank/openapi/gateway-bank-banking-account-balances-api-openapi.yml
- filename: gateway-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Gateway Bank Banking Account Direct Debits API
  slug: gateway-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gateway-bank/openapi/gateway-bank-banking-account-direct-debits-api-openapi.yml
- filename: gateway-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Gateway Bank Banking Account Scheduled Payments API
  slug: gateway-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gateway-bank/openapi/gateway-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: gateway-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Gateway Bank Banking Account Transactions API
  slug: gateway-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gateway-bank/openapi/gateway-bank-banking-account-transactions-api-openapi.yml
- filename: gateway-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Gateway Bank Banking Accounts API
  slug: gateway-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gateway-bank/openapi/gateway-bank-banking-accounts-api-openapi.yml
- filename: gateway-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Gateway Bank Banking Payees API
  slug: gateway-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gateway-bank/openapi/gateway-bank-banking-payees-api-openapi.yml
- filename: gateway-bank-banking-products-api-openapi.yml
  format: yaml
  label: Gateway Bank Banking Products API
  slug: gateway-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gateway-bank/openapi/gateway-bank-banking-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gatewaybank.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: www.gatewaybank.com.au
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 12 18:21:15 2027 GMT
  host: public.cdr-api.gatewaybank.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Gateway Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gateway Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Gateway Bank
provider_slug: gateway-bank
slug: gateway-bank-domain-security
source_filename: gateway-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gatewaybank.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: null\n- host: public.cdr-api.gatewaybank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 18:21:15 2027 GMT\n  hsts: null\ndomains:\n- domain: gatewaybank.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gateway-bank/security/gateway-bank-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Mutual Bank
- Customer Owned
- Australia
- Product Reference Data
---
