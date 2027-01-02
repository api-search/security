---
api_specs:
- filename: gc-mutual-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: G&C Mutual Bank Banking Account Balances API
  slug: gc-mutual-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-mutual-bank/openapi/gc-mutual-bank-banking-account-balances-api-openapi.yml
- filename: gc-mutual-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: G&C Mutual Bank Banking Account Direct Debits API
  slug: gc-mutual-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-mutual-bank/openapi/gc-mutual-bank-banking-account-direct-debits-api-openapi.yml
- filename: gc-mutual-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: G&C Mutual Bank Banking Account Scheduled Payments API
  slug: gc-mutual-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-mutual-bank/openapi/gc-mutual-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: gc-mutual-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: G&C Mutual Bank Banking Account Transactions API
  slug: gc-mutual-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-mutual-bank/openapi/gc-mutual-bank-banking-account-transactions-api-openapi.yml
- filename: gc-mutual-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: G&C Mutual Bank Banking Accounts API
  slug: gc-mutual-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-mutual-bank/openapi/gc-mutual-bank-banking-accounts-api-openapi.yml
- filename: gc-mutual-bank-banking-payees-api-openapi.yml
  format: yaml
  label: G&C Mutual Bank Banking Payees API
  slug: gc-mutual-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-mutual-bank/openapi/gc-mutual-bank-banking-payees-api-openapi.yml
- filename: gc-mutual-bank-banking-products-api-openapi.yml
  format: yaml
  label: G&C Mutual Bank Banking Products API
  slug: gc-mutual-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-mutual-bank/openapi/gc-mutual-bank-banking-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: unity.bank
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gcmutualbank.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- host: unity.bank
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1130)'
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: ibank.gcmutualbank.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: G&C Mutual Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for G&C Mutual Bank, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: G&C Mutual Bank
provider_slug: gc-mutual-bank
slug: gc-mutual-bank-domain-security
source_filename: gc-mutual-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unity.bank\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1130)'\n  hsts: null\n- host: ibank.gcmutualbank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: unity.bank\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gcmutualbank.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gc-mutual-bank/security/gc-mutual-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Data Right
- Consumer Banking
- Mutual Bank
- Australia
---
