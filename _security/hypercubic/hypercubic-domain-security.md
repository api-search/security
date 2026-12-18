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
  domain: hypercubic.ai
  spf: true
hosts:
- cert_expires: Jan 29 20:59:57 2027 GMT
  host: www.hypercubic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hypercubic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hypercubic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hypercubic
provider_slug: hypercubic
slug: hypercubic-domain-security
source_filename: hypercubic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hypercubic.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 20:59:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hypercubic.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hypercubic/security/hypercubic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mainframe
- COBOL
- Modernization
- Artificial Intelligence
- AI Agents
- z/OS
- Developer Tools
- Legacy Systems
---
