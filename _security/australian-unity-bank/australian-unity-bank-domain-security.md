---
api_specs:
- filename: australian-unity-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Australian Unity Bank Banking Account Balances API
  slug: australian-unity-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-unity-bank/openapi/australian-unity-bank-banking-account-balances-api-openapi.yml
- filename: australian-unity-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Australian Unity Bank Banking Account Direct Debits API
  slug: australian-unity-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-unity-bank/openapi/australian-unity-bank-banking-account-direct-debits-api-openapi.yml
- filename: australian-unity-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Australian Unity Bank Banking Account Scheduled Payments API
  slug: australian-unity-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-unity-bank/openapi/australian-unity-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: australian-unity-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Australian Unity Bank Banking Account Transactions API
  slug: australian-unity-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-unity-bank/openapi/australian-unity-bank-banking-account-transactions-api-openapi.yml
- filename: australian-unity-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Australian Unity Bank Banking Accounts API
  slug: australian-unity-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-unity-bank/openapi/australian-unity-bank-banking-accounts-api-openapi.yml
- filename: australian-unity-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Australian Unity Bank Banking Payees API
  slug: australian-unity-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-unity-bank/openapi/australian-unity-bank-banking-payees-api-openapi.yml
- filename: australian-unity-bank-banking-products-api-openapi.yml
  format: yaml
  label: Australian Unity Bank Banking Products API
  slug: australian-unity-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/australian-unity-bank/openapi/australian-unity-bank-banking-products-api-openapi.yml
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
  domain: australianunity.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - miro
hosts:
- cert_expires: May 20 23:59:59 2027 GMT
  host: www.australianunity.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: open-banking.australianunity.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Australian Unity Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Australian Unity Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Australian Unity Bank
provider_slug: australian-unity-bank
slug: australian-unity-bank-domain-security
source_filename: australian-unity-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.australianunity.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: open-banking.australianunity.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: australianunity.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/australian-unity-bank/security/australian-unity-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Mutual
- Product Reference Data
---
