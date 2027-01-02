---
api_specs:
- filename: judo-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Judo Bank Banking Account Balances API
  slug: judo-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judo-bank/openapi/judo-bank-banking-account-balances-api-openapi.yml
- filename: judo-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Judo Bank Banking Account Direct Debits API
  slug: judo-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judo-bank/openapi/judo-bank-banking-account-direct-debits-api-openapi.yml
- filename: judo-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Judo Bank Banking Account Scheduled Payments API
  slug: judo-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judo-bank/openapi/judo-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: judo-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Judo Bank Banking Account Transactions API
  slug: judo-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judo-bank/openapi/judo-bank-banking-account-transactions-api-openapi.yml
- filename: judo-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Judo Bank Banking Accounts API
  slug: judo-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judo-bank/openapi/judo-bank-banking-accounts-api-openapi.yml
- filename: judo-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Judo Bank Banking Payees API
  slug: judo-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judo-bank/openapi/judo-bank-banking-payees-api-openapi.yml
- filename: judo-bank-banking-products-api-openapi.yml
  format: yaml
  label: Judo Bank Banking Products API
  slug: judo-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judo-bank/openapi/judo-bank-banking-products-api-openapi.yml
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
  domain: judo.bank
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - docusign
  - github
  - microsoft
hosts:
- cert_expires: Feb 11 05:33:26 2027 GMT
  host: www.judo.bank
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
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: public.open.judo.bank
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Judo Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Judo Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Judo Bank
provider_slug: judo-bank
slug: judo-bank-domain-security
source_filename: judo-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.judo.bank\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:33:26 2027 GMT\n  hsts: null\n- host: public.open.judo.bank\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: judo.bank\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - docusign\n  - github\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/judo-bank/security/judo-bank-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- SME Lending
- Product Reference Data
---
