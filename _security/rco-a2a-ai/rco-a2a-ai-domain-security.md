---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-11-22'
    index:
    - alpn:
      - h2
      target: rco-a2a.ai
    published: true
  dnssec: true
  domain: rco-a2a.ai
  spf: false
hosts:
- cert_expires: Jan 27 05:50:09 2027 GMT
  host: rco-a2a.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Allooloo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Allooloo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Allooloo
provider_slug: rco-a2a-ai
slug: rco-a2a-ai-domain-security
source_filename: rco-a2a-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rco-a2a.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 05:50:09 2027 GMT\n  hsts: false\ndomains:\n- domain: rco-a2a.ai\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: true\n    index:\n    - target: rco-a2a.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/rco-a2a-ai/security/rco-a2a-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Capital Markets
- AI Audit Trail
- Enterprise AI
---
