---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rise2.ai
  spf: true
hosts:
- cert_expires: Jan 10 10:08:50 2027 GMT
  host: rise2.ai
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rise2 AI Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rise2 AI Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Rise2 AI Labs
provider_slug: rise2-ai
slug: rise2-ai-domain-security
source_filename: rise2-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rise2.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 10:08:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: rise2.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rise2-ai/security/rise2-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- AI Agents
- Education
- Robotics
- Data
---
