---
api_specs:
- filename: ubank-banking-account-balances-api-openapi.yml
  format: yaml
  label: ubank Banking Account Balances API
  slug: ubank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubank/openapi/ubank-banking-account-balances-api-openapi.yml
- filename: ubank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: ubank Banking Account Direct Debits API
  slug: ubank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubank/openapi/ubank-banking-account-direct-debits-api-openapi.yml
- filename: ubank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: ubank Banking Account Scheduled Payments API
  slug: ubank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubank/openapi/ubank-banking-account-scheduled-payments-api-openapi.yml
- filename: ubank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: ubank Banking Account Transactions API
  slug: ubank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubank/openapi/ubank-banking-account-transactions-api-openapi.yml
- filename: ubank-banking-accounts-api-openapi.yml
  format: yaml
  label: ubank Banking Accounts API
  slug: ubank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubank/openapi/ubank-banking-accounts-api-openapi.yml
- filename: ubank-banking-payees-api-openapi.yml
  format: yaml
  label: ubank Banking Payees API
  slug: ubank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubank/openapi/ubank-banking-payees-api-openapi.yml
- filename: ubank-banking-products-api-openapi.yml
  format: yaml
  label: ubank Banking Products API
  slug: ubank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubank/openapi/ubank-banking-products-api-openapi.yml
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
  domain: ubank.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 86400.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - slack
hosts:
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: www.ubank.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 15:29:42 2027 GMT
  host: public.cdr-api.86400.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ubank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ubank, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ubank
provider_slug: ubank
slug: ubank-domain-security
source_filename: ubank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ubank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\n- host: public.cdr-api.86400.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:29:42 2027 GMT\n  hsts: null\ndomains:\n- domain: ubank.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: 86400.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - slack\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ubank/security/ubank-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Banks
- Banking
- Open Banking
- CDR
- Consumer Data Right
- Product Reference Data
- Digital Bank
- Consumer Banking
- Australia
---
