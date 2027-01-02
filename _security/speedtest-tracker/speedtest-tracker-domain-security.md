---
api_specs:
- filename: speedtest-tracker-openapi-generated.yml
  format: yaml
  label: Speedtest Tracker API
  slug: speedtest-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speedtest-tracker/openapi/_ae-authored/speedtest-tracker-openapi-generated.yml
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
  domain: speedtest-tracker.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 15:27:50 2027 GMT
  host: docs.speedtest-tracker.dev
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Speedtest Tracker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Speedtest Tracker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Speedtest Tracker
provider_slug: speedtest-tracker
slug: speedtest-tracker-domain-security
source_filename: speedtest-tracker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.speedtest-tracker.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 15:27:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: speedtest-tracker.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/speedtest-tracker/security/speedtest-tracker-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Self-Hosted
- Monitoring
- Speed Test
- Docker
- Open Source
---
