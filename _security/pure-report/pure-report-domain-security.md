---
api_specs:
- filename: pure-report-openapi-generated.yml
  format: yaml
  label: pure-report API
  slug: pure-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure-report/openapi/_ae-authored/pure-report-openapi-generated.yml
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
  domain: pure.report
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 23:34:46 2027 GMT
  host: pure.report
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: pure-report Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pure-report, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: pure-report
provider_slug: pure-report
slug: pure-report-domain-security
source_filename: pure-report-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pure.report\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:34:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pure.report\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pure-report/security/pure-report-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- News
- Media
- News Intelligence
- Daily Digest
---
