---
api_specs:
- filename: seedaudio-now-audio-api-openapi.yml
  format: yaml
  label: SeedAudio Audio API
  slug: seedaudio-now-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seedaudio-now/openapi/seedaudio-now-audio-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: seedaudio.now
  spf: true
hosts:
- cert_expires: Jan 15 16:21:24 2027 GMT
  host: seedaudio.now
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SeedAudio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SeedAudio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SeedAudio
provider_slug: seedaudio-now
slug: seedaudio-now-domain-security
source_filename: seedaudio-now-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seedaudio.now\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 16:21:24 2027 GMT\n  hsts: false\ndomains:\n- domain: seedaudio.now\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seedaudio-now/security/seedaudio-now-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Audio Generation
- Media
- Software-as-a-Service
---
