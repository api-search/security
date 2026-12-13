---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: cardboard.ai
  spf: true
hosts:
- cert_expires: Jan 17 06:23:27 2027 GMT
  host: www.cardboard.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 20 13:18:12 2027 GMT
  host: docs.cardboard.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cardboard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cardboard, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cardboard
provider_slug: cardboard-ai
slug: cardboard-ai-domain-security
source_filename: cardboard-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cardboard.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 06:23:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.cardboard.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 13:18:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cardboard.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cardboard-ai/security/cardboard-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Generation
- AI Agents
- Browser App
- Generative AI
- MCP
- Mac App
- Video Editing
---
