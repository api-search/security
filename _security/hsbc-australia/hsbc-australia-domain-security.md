---
api_specs:
- filename: hsbc-australia-banking-account-balances-api-openapi.yml
  format: yaml
  label: HSBC Bank Australia Banking Account Balances API
  slug: hsbc-australia-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsbc-australia/openapi/hsbc-australia-banking-account-balances-api-openapi.yml
- filename: hsbc-australia-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: HSBC Bank Australia Banking Account Direct Debits API
  slug: hsbc-australia-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsbc-australia/openapi/hsbc-australia-banking-account-direct-debits-api-openapi.yml
- filename: hsbc-australia-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: HSBC Bank Australia Banking Account Scheduled Payments API
  slug: hsbc-australia-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsbc-australia/openapi/hsbc-australia-banking-account-scheduled-payments-api-openapi.yml
- filename: hsbc-australia-banking-account-transactions-api-openapi.yml
  format: yaml
  label: HSBC Bank Australia Banking Account Transactions API
  slug: hsbc-australia-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsbc-australia/openapi/hsbc-australia-banking-account-transactions-api-openapi.yml
- filename: hsbc-australia-banking-accounts-api-openapi.yml
  format: yaml
  label: HSBC Bank Australia Banking Accounts API
  slug: hsbc-australia-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsbc-australia/openapi/hsbc-australia-banking-accounts-api-openapi.yml
- filename: hsbc-australia-banking-payees-api-openapi.yml
  format: yaml
  label: HSBC Bank Australia Banking Payees API
  slug: hsbc-australia-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsbc-australia/openapi/hsbc-australia-banking-payees-api-openapi.yml
- filename: hsbc-australia-banking-products-api-openapi.yml
  format: yaml
  label: HSBC Bank Australia Banking Products API
  slug: hsbc-australia-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsbc-australia/openapi/hsbc-australia-banking-products-api-openapi.yml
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
  domain: hsbc.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - google
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hsbc.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - docusign
  - github
  - google
  - webex
hosts:
- cert_expires: May  7 23:59:59 2027 GMT
  host: www.hsbc.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: develop.hsbc.com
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
- cert_expires: Jun 10 23:59:59 2027 GMT
  host: public.ob.hsbc.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HSBC Bank Australia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HSBC Bank Australia, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HSBC Bank Australia
provider_slug: hsbc-australia
slug: hsbc-australia-domain-security
source_filename: hsbc-australia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hsbc.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: develop.hsbc.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public.ob.hsbc.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hsbc.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - google\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: hsbc.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - docusign\n  - github\n  - google\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hsbc-australia/security/hsbc-australia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Data Right
- Consumer Banking
- Australia
- Product Reference Data
---
