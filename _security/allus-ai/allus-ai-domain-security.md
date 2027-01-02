---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: allus.ai
  spf: true
hosts:
- cert_expires: Feb  7 20:48:30 2027 GMT
  host: allus.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Allus AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Allus AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Allus AI
provider_slug: allus-ai
slug: allus-ai-domain-security
source_filename: allus-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: allus.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 20:48:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: allus.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/allus-ai/security/allus-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Computer Vision
- Foundation Models
- Manufacturing
- Industrial AI
- Edge AI
- Video Analytics
---
