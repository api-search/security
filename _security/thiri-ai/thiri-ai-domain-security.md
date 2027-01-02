---
api_specs:
- filename: thiri-ai-openapi-generated.yml
  format: yaml
  label: THIRI API
  slug: thiri-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thiri-ai/openapi/_ae-authored/thiri-ai-openapi-generated.yml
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
  domain: thiri.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 14:53:36 2027 GMT
  host: thiri.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 06:15:50 2027 GMT
  host: chords.thiri.ai
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: THIRI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for THIRI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: THIRI
provider_slug: thiri-ai
slug: thiri-ai-domain-security
source_filename: thiri-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thiri.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 14:53:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: chords.thiri.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 06:15:50 2027 GMT\n  hsts: null\ndomains:\n- domain: thiri.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thiri-ai/security/thiri-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Music
- Artificial Intelligence
- Music Theory
- Developer Tools
---
