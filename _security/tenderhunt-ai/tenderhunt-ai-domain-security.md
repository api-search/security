---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tenderhunt.ai
  spf: false
hosts:
- cert_expires: Feb 13 01:28:51 2027 GMT
  host: tenderhunt.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TenderHunt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TenderHunt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: TenderHunt
provider_slug: tenderhunt-ai
slug: tenderhunt-ai-domain-security
source_filename: tenderhunt-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tenderhunt.ai\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 13 01:28:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tenderhunt.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tenderhunt-ai/security/tenderhunt-ai-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Artificial Intelligence
- Procurement
- Belarus
- Tender Search
- Chatbots
---
