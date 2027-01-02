---
api_specs:
- filename: betterlytics-io-openapi-generated.yml
  format: yaml
  label: Betterlytics API
  slug: betterlytics-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betterlytics-io/openapi/_ae-authored/betterlytics-io-openapi-generated.yml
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
  domain: betterlytics.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 22:06:15 2027 GMT
  host: betterlytics.io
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
name: Betterlytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Betterlytics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Betterlytics
provider_slug: betterlytics-io
slug: betterlytics-io-domain-security
source_filename: betterlytics-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: betterlytics.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 22:06:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: betterlytics.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/betterlytics-io/security/betterlytics-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Session Replay
- Error Tracking
- Core Web Vitals
- Uptime Monitoring
- Open Source
---
