---
api_specs:
- filename: praetorium-gg-v1-openapi.json
  format: json
  label: Praetorium game reference API V1 API
  slug: praetorium-game-reference-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praetorium-gg/openapi/_original/praetorium-gg-v1-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: praetorium.gg
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 17:38:07 2027 GMT
  host: praetorium.gg
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Praetorium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Praetorium, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Praetorium
provider_slug: praetorium-gg
slug: praetorium-gg-domain-security
source_filename: praetorium-gg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: praetorium.gg\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 17:38:07 2027 GMT\n  hsts: false\ndomains:\n- domain: praetorium.gg\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/praetorium-gg/security/praetorium-gg-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Warhammer
- Gaming
- Open Source
- Army Builder
- Simulator
---
