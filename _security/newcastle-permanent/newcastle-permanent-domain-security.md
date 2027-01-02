---
api_specs:
- filename: newcastle-permanent-banking-account-balances-api-openapi.yml
  format: yaml
  label: Newcastle Permanent Building Society Banking Account Balances API
  slug: newcastle-permanent-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle-permanent/openapi/newcastle-permanent-banking-account-balances-api-openapi.yml
- filename: newcastle-permanent-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Newcastle Permanent Building Society Banking Account Direct Debits API
  slug: newcastle-permanent-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle-permanent/openapi/newcastle-permanent-banking-account-direct-debits-api-openapi.yml
- filename: newcastle-permanent-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Newcastle Permanent Building Society Banking Account Scheduled Payments API
  slug: newcastle-permanent-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle-permanent/openapi/newcastle-permanent-banking-account-scheduled-payments-api-openapi.yml
- filename: newcastle-permanent-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Newcastle Permanent Building Society Banking Account Transactions API
  slug: newcastle-permanent-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle-permanent/openapi/newcastle-permanent-banking-account-transactions-api-openapi.yml
- filename: newcastle-permanent-banking-accounts-api-openapi.yml
  format: yaml
  label: Newcastle Permanent Building Society Banking Accounts API
  slug: newcastle-permanent-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle-permanent/openapi/newcastle-permanent-banking-accounts-api-openapi.yml
- filename: newcastle-permanent-banking-api-openapi.yml
  format: yaml
  label: Newcastle Permanent Building Society Banking API
  slug: newcastle-permanent-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle-permanent/openapi/newcastle-permanent-banking-api-openapi.yml
- filename: newcastle-permanent-banking-payees-api-openapi.yml
  format: yaml
  label: Newcastle Permanent Building Society Banking Payees API
  slug: newcastle-permanent-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle-permanent/openapi/newcastle-permanent-banking-payees-api-openapi.yml
- filename: newcastle-permanent-banking-products-api-openapi.yml
  format: yaml
  label: Newcastle Permanent Building Society Banking Products API
  slug: newcastle-permanent-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle-permanent/openapi/newcastle-permanent-banking-products-api-openapi.yml
- filename: newcastle-permanent-common-api-openapi.yml
  format: yaml
  label: Newcastle Permanent Building Society Common API
  slug: newcastle-permanent-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newcastle-permanent/openapi/newcastle-permanent-common-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: newcastlepermanent.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jun 10 23:59:59 2027 GMT
  host: www.newcastlepermanent.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  4 23:59:59 2027 GMT
  host: developer.newcastlepermanent.com.au
  hsts: true
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: openbank.newcastlepermanent.com.au
  hsts: true
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Newcastle Permanent Building Society Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Newcastle Permanent Building Society, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Newcastle Permanent Building Society
provider_slug: newcastle-permanent
slug: newcastle-permanent-domain-security
source_filename: newcastle-permanent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.newcastlepermanent.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 23:59:59 2027 GMT\n  hsts: null\n- host: developer.newcastlepermanent.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: true\n- host: openbank.newcastlepermanent.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: true\ndomains:\n- domain: newcastlepermanent.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/newcastle-permanent/security/newcastle-permanent-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Building Society
- Mutual
- Australia
---
