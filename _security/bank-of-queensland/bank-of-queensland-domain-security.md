---
api_specs:
- filename: bank-of-queensland-banking-account-balances-api-openapi.yml
  format: yaml
  label: Bank of Queensland Banking Account Balances API
  slug: bank-of-queensland-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-queensland/openapi/bank-of-queensland-banking-account-balances-api-openapi.yml
- filename: bank-of-queensland-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Bank of Queensland Banking Account Direct Debits API
  slug: bank-of-queensland-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-queensland/openapi/bank-of-queensland-banking-account-direct-debits-api-openapi.yml
- filename: bank-of-queensland-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Bank of Queensland Banking Account Scheduled Payments API
  slug: bank-of-queensland-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-queensland/openapi/bank-of-queensland-banking-account-scheduled-payments-api-openapi.yml
- filename: bank-of-queensland-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Bank of Queensland Banking Account Transactions API
  slug: bank-of-queensland-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-queensland/openapi/bank-of-queensland-banking-account-transactions-api-openapi.yml
- filename: bank-of-queensland-banking-accounts-api-openapi.yml
  format: yaml
  label: Bank of Queensland Banking Accounts API
  slug: bank-of-queensland-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-queensland/openapi/bank-of-queensland-banking-accounts-api-openapi.yml
- filename: bank-of-queensland-banking-payees-api-openapi.yml
  format: yaml
  label: Bank of Queensland Banking Payees API
  slug: bank-of-queensland-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-queensland/openapi/bank-of-queensland-banking-payees-api-openapi.yml
- filename: bank-of-queensland-banking-products-api-openapi.yml
  format: yaml
  label: Bank of Queensland Banking Products API
  slug: bank-of-queensland-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bank-of-queensland/openapi/bank-of-queensland-banking-products-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: boq.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: www.boq.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: api.cds.boq.com.au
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
name: Bank of Queensland Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bank of Queensland, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bank of Queensland
provider_slug: bank-of-queensland
slug: bank-of-queensland-domain-security
source_filename: bank-of-queensland-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.boq.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: null\n- host: api.cds.boq.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: boq.com.au\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bank-of-queensland/security/bank-of-queensland-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Product Reference Data
- ADI
---
