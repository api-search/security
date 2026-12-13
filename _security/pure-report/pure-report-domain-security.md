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
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: pure.report
  spf: false
hosts:
- cert_expires: Feb 19 23:34:46 2027 GMT
  host: pure.report
  hsts: true
  hsts_max_age: 31536000
  https: true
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
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pure.report\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:34:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pure.report\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pure-report/security/pure-report-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- News
- Media
- News Intelligence
- Daily Digest
---
