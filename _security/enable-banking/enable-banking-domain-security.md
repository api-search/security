---
api_specs:
- filename: enable-banking-accounts-data-api-openapi.yml
  format: yaml
  label: Enable Banking Accounts data API
  slug: enable-banking-accounts-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enable-banking/openapi/enable-banking-accounts-data-api-openapi.yml
- filename: enable-banking-misc-api-openapi.yml
  format: yaml
  label: Enable Banking Misc API
  slug: enable-banking-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enable-banking/openapi/enable-banking-misc-api-openapi.yml
- filename: enable-banking-payments-api-openapi.yml
  format: yaml
  label: Enable Banking Payments API
  slug: enable-banking-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enable-banking/openapi/enable-banking-payments-api-openapi.yml
- filename: enable-banking-user-sessions-api-openapi.yml
  format: yaml
  label: Enable Banking User sessions API
  slug: enable-banking-user-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enable-banking/openapi/enable-banking-user-sessions-api-openapi.yml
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
  domain: enablebanking.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
  - microsoft
hosts:
- cert_expires: Jan 29 12:03:57 2027 GMT
  host: www.enablebanking.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 12:03:57 2027 GMT
  host: enablebanking.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 14:05:45 2027 GMT
  host: api.enablebanking.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Enable Banking Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enable Banking, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Enable Banking
provider_slug: enable-banking
slug: enable-banking-domain-security
source_filename: enable-banking-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.enablebanking.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:03:57 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: enablebanking.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:03:57 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.enablebanking.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 14:05:45 2027 GMT\n  hsts: null\ndomains:\n- domain: enablebanking.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/enable-banking/security/enable-banking-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Open Banking
- PSD2
- AISP
- PISP
- Banking
- Financial Services
- Account Aggregation
- Payment Initiation
- Europe
- Nordic
- Finland
- Compliance
- eIDAS
- DORA
- GDPR
- Strong Customer Authentication
---
