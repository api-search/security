---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: centauri-ai.tech
  spf: true
hosts:
- cert_expires: Mar  5 10:47:15 2027 GMT
  host: centauri-ai.tech
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Centauri AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Centauri AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Centauri AI
provider_slug: centauri-ai
slug: centauri-ai-domain-security
source_filename: centauri-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: centauri-ai.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 10:47:15 2027 GMT\n  hsts: false\ndomains:\n- domain: centauri-ai.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/centauri-ai/security/centauri-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Data Analytics
- Virtual Assistant
- Software-as-a-Service
- Machine Learning
---
