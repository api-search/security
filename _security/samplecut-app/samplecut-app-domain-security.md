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
- caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-11-23'
    index:
    - alpn:
      - mcp
      target: api.samplecut.app
    published: true
  dnssec: true
  domain: samplecut.app
  spf: true
hosts:
- cert_expires: Feb  3 08:24:50 2027 GMT
  host: samplecut.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Samplecut Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Samplecut, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Samplecut
provider_slug: samplecut-app
slug: samplecut-app-domain-security
source_filename: samplecut-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: samplecut.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 08:24:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: samplecut.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: true\n    index:\n    - target: api.samplecut.app\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/samplecut-app/security/samplecut-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Video to audio
- YouTube
- TikTok
- Instagram
- SoundCloud
---
