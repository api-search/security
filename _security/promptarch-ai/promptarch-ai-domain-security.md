---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: promptarch.ai
  spf: true
hosts:
- cert_expires: Feb  6 23:56:29 2027 GMT
  host: promptarch.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PromptArch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PromptArch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PromptArch
provider_slug: promptarch-ai
slug: promptarch-ai-domain-security
source_filename: promptarch-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: promptarch.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:56:29 2027 GMT\n  hsts: false\ndomains:\n- domain: promptarch.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/promptarch-ai/security/promptarch-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Prompt Builder
- Context Engineering
- AI Agents
- Developer Tools
- CLI
- Quality Scoring
---
