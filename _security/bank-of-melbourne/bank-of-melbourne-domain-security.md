---
api_specs:
- filename: bank-of-melbourne-cds-banking-products-openapi.yml
  format: yaml
  label: Bank of Melbourne CDR Product Reference Data API
  slug: bank-of-melbourne-cdr-product-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-melbourne/openapi/bank-of-melbourne-cds-banking-products-openapi.yml
- filename: bank-of-melbourne-cds-banking-products-openapi.yml
  format: yaml
  label: Bank of Melbourne CDR Accounts & Balances API
  slug: bank-of-melbourne-cdr-accounts-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-melbourne/openapi/bank-of-melbourne-cds-banking-products-openapi.yml
- filename: bank-of-melbourne-cds-banking-products-openapi.yml
  format: yaml
  label: Bank of Melbourne CDR Transactions API
  slug: bank-of-melbourne-cdr-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-melbourne/openapi/bank-of-melbourne-cds-banking-products-openapi.yml
- filename: bank-of-melbourne-cds-banking-products-openapi.yml
  format: yaml
  label: Bank of Melbourne CDR Direct Debits & Scheduled Payments API
  slug: bank-of-melbourne-cdr-direct-debits-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-melbourne/openapi/bank-of-melbourne-cds-banking-products-openapi.yml
- filename: bank-of-melbourne-cds-banking-products-openapi.yml
  format: yaml
  label: Bank of Melbourne CDR Payees API
  slug: bank-of-melbourne-cdr-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-melbourne/openapi/bank-of-melbourne-cds-banking-products-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bankofmelbourne.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 23:59:59 2027 GMT
  host: www.bankofmelbourne.com.au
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
- cert_expires: Jun 19 21:34:50 2027 GMT
  host: digital-api.bankofmelbourne.com.au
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
name: Bank of Melbourne Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bank of Melbourne, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bank of Melbourne
provider_slug: bank-of-melbourne
slug: bank-of-melbourne-domain-security
source_filename: bank-of-melbourne-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bankofmelbourne.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: digital-api.bankofmelbourne.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 21:34:50 2027 GMT\n  hsts: null\ndomains:\n- domain: bankofmelbourne.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bank-of-melbourne/security/bank-of-melbourne-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Product Reference Data
- ADI
- Westpac Group
---
