---
api_specs:
- filename: cobee-companies-api-openapi.yml
  format: yaml
  label: Cobee by Pluxee Companies API
  slug: cobee-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobee/openapi/cobee-companies-api-openapi.yml
- filename: cobee-oauth-api-openapi.yml
  format: yaml
  label: Cobee by Pluxee OAUTH API
  slug: cobee-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobee/openapi/cobee-oauth-api-openapi.yml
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
  domain: cobee.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - postman
  - twilio
hosts:
- cert_expires: Feb  6 01:05:06 2027 GMT
  host: cobee.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 06:32:17 2027 GMT
  host: docs.api.cobee.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: public-api.cobee.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cobee by Pluxee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cobee by Pluxee, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cobee by Pluxee
provider_slug: cobee
slug: cobee-domain-security
source_filename: cobee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cobee.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 01:05:06 2027 GMT\n  hsts: false\n- host: docs.api.cobee.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 06:32:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: public-api.cobee.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cobee.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/cobee/security/cobee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Employee Benefits
- Compensation
- Human Resources
- Payroll
- Fintech
- Spain
- Flexible Benefits
---
