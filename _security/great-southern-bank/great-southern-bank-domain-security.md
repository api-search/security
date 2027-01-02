---
api_specs:
- filename: great-southern-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Great Southern Bank Banking Account Balances API
  slug: great-southern-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/great-southern-bank/openapi/great-southern-bank-banking-account-balances-api-openapi.yml
- filename: great-southern-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Great Southern Bank Banking Account Direct Debits API
  slug: great-southern-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/great-southern-bank/openapi/great-southern-bank-banking-account-direct-debits-api-openapi.yml
- filename: great-southern-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Great Southern Bank Banking Account Scheduled Payments API
  slug: great-southern-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/great-southern-bank/openapi/great-southern-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: great-southern-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Great Southern Bank Banking Account Transactions API
  slug: great-southern-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/great-southern-bank/openapi/great-southern-bank-banking-account-transactions-api-openapi.yml
- filename: great-southern-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Great Southern Bank Banking Accounts API
  slug: great-southern-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/great-southern-bank/openapi/great-southern-bank-banking-accounts-api-openapi.yml
- filename: great-southern-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Great Southern Bank Banking Payees API
  slug: great-southern-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/great-southern-bank/openapi/great-southern-bank-banking-payees-api-openapi.yml
- filename: great-southern-bank-banking-products-api-openapi.yml
  format: yaml
  label: Great Southern Bank Banking Products API
  slug: great-southern-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/great-southern-bank/openapi/great-southern-bank-banking-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild ";"
  - 0 iodef "mailto:dns.admin@gsb.com.au"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: greatsouthernbank.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Feb 25 08:52:31 2027 GMT
  host: www.greatsouthernbank.com.au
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
- cert_expires: Jan 28 07:31:11 2027 GMT
  host: api.open-banking.greatsouthernbank.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Great Southern Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Great Southern Bank, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Great Southern Bank
provider_slug: great-southern-bank
slug: great-southern-bank-domain-security
source_filename: great-southern-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.greatsouthernbank.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:52:31 2027 GMT\n  hsts: null\n- host: api.open-banking.greatsouthernbank.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 07:31:11 2027 GMT\n  hsts: null\ndomains:\n- domain: greatsouthernbank.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \";\"\n  - 0 iodef \"mailto:dns.admin@gsb.com.au\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/great-southern-bank/security/great-southern-bank-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Customer Owned
- Product Reference Data
---
