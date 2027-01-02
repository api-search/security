---
api_specs:
- filename: samplecut-app-downloads-api-openapi.yml
  format: yaml
  label: Samplecut Downloads API
  slug: samplecut-app-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samplecut-app/openapi/samplecut-app-downloads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      target: api.samplecut.app
    published: true
  dnssec: true
  dnssec_validated: true
  domain: samplecut.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 08:24:50 2027 GMT
  host: samplecut.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 14:10:03 2027 GMT
  host: api.samplecut.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Samplecut Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Samplecut, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Samplecut
provider_slug: samplecut-app
slug: samplecut-app-domain-security
source_filename: samplecut-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: samplecut.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 08:24:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.samplecut.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 14:10:03 2027 GMT\n  hsts: null\ndomains:\n- domain: samplecut.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: api.samplecut.app\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/samplecut-app/security/samplecut-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Video To Audio
- YouTube
- TikTok
- Instagram
- SoundCloud
---
