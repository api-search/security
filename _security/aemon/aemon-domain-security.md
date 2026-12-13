---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: true
  domain: aemon.ai
  spf: true
hosts:
- cert_expires: Feb 16 13:25:35 2027 GMT
  host: aemon.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aemon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aemon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Aemon
provider_slug: aemon
slug: aemon-domain-security
source_filename: aemon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aemon.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 13:25:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aemon.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aemon/security/aemon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Research
- Optimization
- Autonomous Agents
- Developer Tools
- Y Combinator
---
