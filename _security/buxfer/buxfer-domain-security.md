---
api_specs:
- filename: buxfer-accounts-api-openapi.yml
  format: yaml
  label: Buxfer Accounts API
  slug: buxfer-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buxfer/openapi/buxfer-accounts-api-openapi.yml
- filename: buxfer-authentication-api-openapi.yml
  format: yaml
  label: Buxfer Authentication API
  slug: buxfer-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buxfer/openapi/buxfer-authentication-api-openapi.yml
- filename: buxfer-organization-api-openapi.yml
  format: yaml
  label: Buxfer Organization API
  slug: buxfer-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buxfer/openapi/buxfer-organization-api-openapi.yml
- filename: buxfer-social-api-openapi.yml
  format: yaml
  label: Buxfer Social API
  slug: buxfer-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buxfer/openapi/buxfer-social-api-openapi.yml
- filename: buxfer-transactions-api-openapi.yml
  format: yaml
  label: Buxfer Transactions API
  slug: buxfer-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buxfer/openapi/buxfer-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "symantec.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: buxfer.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: May 19 23:59:59 2027 GMT
  host: www.buxfer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Buxfer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Buxfer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Buxfer
provider_slug: buxfer
slug: buxfer-domain-security
source_filename: buxfer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.buxfer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: buxfer.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"symantec.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buxfer/security/buxfer-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Company
- Personal Finance
- Money Management
- Budgeting
- Banking
- Fintech
- Financial Data
- Transaction
- Investment
- Expense Tracking
---
