---
api_specs:
- filename: up-bank-accounts-api-openapi.yml
  format: yaml
  label: Up Accounts API
  slug: up-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-accounts-api-openapi.yml
- filename: up-bank-attachments-api-openapi.yml
  format: yaml
  label: Up Attachments API
  slug: up-bank-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-attachments-api-openapi.yml
- filename: up-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Up Banking Account Balances API
  slug: up-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-account-balances-api-openapi.yml
- filename: up-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Up Banking Account Direct Debits API
  slug: up-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-account-direct-debits-api-openapi.yml
- filename: up-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Up Banking Account Scheduled Payments API
  slug: up-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: up-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Up Banking Account Transactions API
  slug: up-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-account-transactions-api-openapi.yml
- filename: up-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Up Banking Accounts API
  slug: up-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-accounts-api-openapi.yml
- filename: up-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Up Banking Payees API
  slug: up-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-payees-api-openapi.yml
- filename: up-bank-banking-products-api-openapi.yml
  format: yaml
  label: Up Banking Products API
  slug: up-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-products-api-openapi.yml
- filename: up-bank-categories-api-openapi.yml
  format: yaml
  label: Up Categories API
  slug: up-bank-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-categories-api-openapi.yml
- filename: up-bank-tags-api-openapi.yml
  format: yaml
  label: Up Tags API
  slug: up-bank-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-tags-api-openapi.yml
- filename: up-bank-transactions-api-openapi.yml
  format: yaml
  label: Up Transactions API
  slug: up-bank-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-transactions-api-openapi.yml
- filename: up-bank-utility-endpoints-api-openapi.yml
  format: yaml
  label: Up Utility endpoints API
  slug: up-bank-utility-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-utility-endpoints-api-openapi.yml
- filename: up-bank-webhooks-api-openapi.yml
  format: yaml
  label: Up Webhooks API
  slug: up-bank-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "pki.goog"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: up.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - twilio
hosts:
- cert_expires: Mar  7 05:10:11 2027 GMT
  host: www.up.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 20:08:29 2027 GMT
  host: developer.up.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 06:51:36 2027 GMT
  host: api.up.com.au
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Up Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Up, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Up
provider_slug: up-bank
slug: up-bank-domain-security
source_filename: up-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.up.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 05:10:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.up.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:08:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.up.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 06:51:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: up.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/up-bank/security/up-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Neobank
- Product Reference Data
---
