---
api_specs:
- filename: alviere-account-wallet-api-openapi.yml
  format: yaml
  label: ALVIERE Account Wallet API
  slug: alviere-account-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alviere/openapi/alviere-account-wallet-api-openapi.yml
- filename: alviere-accounts-api-openapi.yml
  format: yaml
  label: ALVIERE Accounts API
  slug: alviere-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alviere/openapi/alviere-accounts-api-openapi.yml
- filename: alviere-authentication-api-openapi.yml
  format: yaml
  label: ALVIERE Authentication API
  slug: alviere-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alviere/openapi/alviere-authentication-api-openapi.yml
- filename: alviere-bank-processing-api-openapi.yml
  format: yaml
  label: ALVIERE Bank Processing API
  slug: alviere-bank-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alviere/openapi/alviere-bank-processing-api-openapi.yml
- filename: alviere-card-issuance-api-openapi.yml
  format: yaml
  label: ALVIERE Card Issuance API
  slug: alviere-card-issuance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alviere/openapi/alviere-card-issuance-api-openapi.yml
- filename: alviere-card-processing-api-openapi.yml
  format: yaml
  label: ALVIERE Card Processing API
  slug: alviere-card-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alviere/openapi/alviere-card-processing-api-openapi.yml
- filename: alviere-remittances-api-openapi.yml
  format: yaml
  label: ALVIERE Remittances API
  slug: alviere-remittances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alviere/openapi/alviere-remittances-api-openapi.yml
- filename: alviere-reporting-api-openapi.yml
  format: yaml
  label: ALVIERE Reporting API
  slug: alviere-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alviere/openapi/alviere-reporting-api-openapi.yml
- filename: alviere-tokenization-api-openapi.yml
  format: yaml
  label: ALVIERE Tokenization API
  slug: alviere-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alviere/openapi/alviere-tokenization-api-openapi.yml
- filename: alviere-treasury-management-api-openapi.yml
  format: yaml
  label: ALVIERE Treasury Management API
  slug: alviere-treasury-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alviere/openapi/alviere-treasury-management-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alviere.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  9 05:13:48 2027 GMT
  host: alviere.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 02:08:19 2027 GMT
  host: developer.alviere.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 16:09:42 2027 GMT
  host: api.snd.alviere.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ALVIERE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ALVIERE, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ALVIERE
provider_slug: alviere
slug: alviere-domain-security
source_filename: alviere-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alviere.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:13:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.alviere.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:08:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.snd.alviere.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 16:09:42 2027 GMT\n  hsts: null\ndomains:\n- domain: alviere.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alviere/security/alviere-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Embedded Finance
- Banking
---
