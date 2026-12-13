---
api_specs:
- filename: pepys-co-openapi-generated.yml
  format: yaml
  label: Pepys API
  slug: pepys-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepys-co/openapi/_ae-authored/pepys-co-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pepys.co
  spf: true
hosts:
- cert_expires: Jan 15 10:13:46 2027 GMT
  host: pepys.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pepys Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pepys, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pepys
provider_slug: pepys-co
slug: pepys-co-domain-security
source_filename: pepys-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pepys.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 10:13:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pepys.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pepys-co/security/pepys-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Transcription
- Artificial Intelligence
- Audio
- Video
- Software-as-a-Service
---
