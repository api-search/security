---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: promptguardscan.space
  spf: false
hosts:
- cert_expires: Feb  4 11:54:07 2027 GMT
  host: promptguardscan.space
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PromptGuard Scan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PromptGuard Scan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PromptGuard Scan
provider_slug: promptguardscan-space
slug: promptguardscan-space-domain-security
source_filename: promptguardscan-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: promptguardscan.space\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 11:54:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: promptguardscan.space\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/promptguardscan-space/security/promptguardscan-space-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Security
- LLM
- Software-as-a-Service
- Prompt Guard
---
