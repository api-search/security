---
api_specs:
- filename: teachers-mutual-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Teachers Mutual Bank Banking Account Balances API
  slug: teachers-mutual-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachers-mutual-bank/openapi/teachers-mutual-bank-banking-account-balances-api-openapi.yml
- filename: teachers-mutual-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Teachers Mutual Bank Banking Account Direct Debits API
  slug: teachers-mutual-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachers-mutual-bank/openapi/teachers-mutual-bank-banking-account-direct-debits-api-openapi.yml
- filename: teachers-mutual-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Teachers Mutual Bank Banking Account Scheduled Payments API
  slug: teachers-mutual-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachers-mutual-bank/openapi/teachers-mutual-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: teachers-mutual-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Teachers Mutual Bank Banking Account Transactions API
  slug: teachers-mutual-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachers-mutual-bank/openapi/teachers-mutual-bank-banking-account-transactions-api-openapi.yml
- filename: teachers-mutual-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Teachers Mutual Bank Banking Accounts API
  slug: teachers-mutual-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachers-mutual-bank/openapi/teachers-mutual-bank-banking-accounts-api-openapi.yml
- filename: teachers-mutual-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Teachers Mutual Bank Banking Payees API
  slug: teachers-mutual-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachers-mutual-bank/openapi/teachers-mutual-bank-banking-payees-api-openapi.yml
- filename: teachers-mutual-bank-banking-products-api-openapi.yml
  format: yaml
  label: Teachers Mutual Bank Banking Products API
  slug: teachers-mutual-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachers-mutual-bank/openapi/teachers-mutual-bank-banking-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tmbank.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tmbl.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb 19 18:51:33 2027 GMT
  host: www.tmbank.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 18:25:23 2027 GMT
  host: ob.tmbl.com.au
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Teachers Mutual Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teachers Mutual Bank, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Teachers Mutual Bank
provider_slug: teachers-mutual-bank
slug: teachers-mutual-bank-domain-security
source_filename: teachers-mutual-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tmbank.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 18:51:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ob.tmbl.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 18:25:23 2027 GMT\n  hsts: null\ndomains:\n- domain: tmbank.com.au\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n- domain: tmbl.com.au\n\
  \  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teachers-mutual-bank/security/teachers-mutual-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Mutual Bank
- Product Reference Data
---
