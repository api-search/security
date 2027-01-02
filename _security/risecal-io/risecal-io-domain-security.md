---
api_specs:
- filename: risecal-io-calendars-api-openapi.yml
  format: yaml
  label: RiseCal Calendars API
  slug: risecal-io-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/risecal-io/openapi/risecal-io-calendars-api-openapi.yml
- filename: risecal-io-events-api-openapi.yml
  format: yaml
  label: RiseCal Events API
  slug: risecal-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/risecal-io/openapi/risecal-io-events-api-openapi.yml
- filename: risecal-io-public-api-openapi.yml
  format: yaml
  label: RiseCal Public API
  slug: risecal-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/risecal-io/openapi/risecal-io-public-api-openapi.yml
- filename: risecal-io-submissions-api-openapi.yml
  format: yaml
  label: RiseCal Submissions API
  slug: risecal-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/risecal-io/openapi/risecal-io-submissions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: risecal.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 22 15:23:10 2027 GMT
  host: risecal.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RiseCal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RiseCal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: RiseCal
provider_slug: risecal-io
slug: risecal-io-domain-security
source_filename: risecal-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: risecal.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 15:23:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: risecal.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/risecal-io/security/risecal-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Calendar
- API
- EventManagement
- Community
- SaaS
---
