---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: popcraft.ai
  spf: false
hosts:
- cert_expires: Jan  9 14:29:43 2027 GMT
  host: popcraft.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Popcraft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Popcraft, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Popcraft
provider_slug: popcraft-ai
slug: popcraft-ai-domain-security
source_filename: popcraft-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: popcraft.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 14:29:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: popcraft.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/popcraft-ai/security/popcraft-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Content Creation
- Video
- Image
- Audio
- Platform
- Company
---
