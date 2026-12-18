---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: flux.ai
  spf: true
hosts:
- cert_expires: Mar  5 01:11:00 2027 GMT
  host: flux.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flux Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flux, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Flux
provider_slug: flux-ai
slug: flux-ai-domain-security
source_filename: flux-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flux.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 01:11:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flux.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flux-ai/security/flux-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Electronics Design
- PCB Design
- Hardware Engineering
- Artificial Intelligence
- CAD
- MCP
---
