---
api_specs:
- filename: voiden-openapi-generated.yml
  format: yaml
  label: Voiden API
  slug: voiden-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voiden/openapi/_ae-authored/voiden-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: voiden.md
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 01:06:40 2027 GMT
  host: voiden.md
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 17:09:49 2027 GMT
  host: docs.voiden.md
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 14:08:04 2027 GMT
  host: echo.voiden.md
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Voiden Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Voiden, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Voiden
provider_slug: voiden
slug: voiden-domain-security
source_filename: voiden-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voiden.md\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 01:06:40 2027 GMT\n  hsts: false\n- host: docs.voiden.md\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 17:09:49 2027 GMT\n  hsts: false\n- host: echo.voiden.md\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:08:04 2027 GMT\n  hsts: false\ndomains:\n- domain: voiden.md\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voiden/security/voiden-domain-security.yml
summary_line: TLSv1.3
tags:
- API Design
- API Testing
- API Documentation
- Developer Tools
- Git-Native
- Markdown
---
