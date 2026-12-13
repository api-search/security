---
api_specs:
- filename: whispermemos-com-openapi-generated.yml
  format: yaml
  label: Whisper Memos API
  slug: whispermemos-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whispermemos-com/openapi/_ae-authored/whispermemos-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: whispermemos.com
  spf: true
hosts:
- cert_expires: Feb  3 08:51:25 2027 GMT
  host: whispermemos.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Whisper Memos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Whisper Memos, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Whisper Memos
provider_slug: whispermemos-com
slug: whispermemos-com-domain-security
source_filename: whispermemos-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whispermemos.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 08:51:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: whispermemos.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whispermemos-com/security/whispermemos-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Voice recorder
- Transcription
- iOS App
- Integration
- Meeting Notes
- Audio Journaling
---
