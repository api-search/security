---
api_specs:
- filename: hyperwave-app-agent-api-openapi.yml
  format: yaml
  label: hyperwave.app Agent API
  slug: hyperwave-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperwave-app/openapi/hyperwave-app-agent-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hyperwave.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 15:03:34 2027 GMT
  host: hyperwave.app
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
name: hyperwave.app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for hyperwave.app, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: hyperwave.app
provider_slug: hyperwave-app
slug: hyperwave-app-domain-security
source_filename: hyperwave-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hyperwave.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 15:03:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hyperwave.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hyperwave-app/security/hyperwave-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- wavetable generator
- audio editor
- synth tools
- sound design
- software synth integration
- hardware synth integration
---
