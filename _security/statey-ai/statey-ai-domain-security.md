---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: statey.ai
  spf: true
hosts:
- cert_expires: Jan 17 19:38:19 2027 GMT
  host: statey.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Statey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Statey, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Statey
provider_slug: statey-ai
slug: statey-ai-domain-security
source_filename: statey-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: statey.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:38:19 2027 GMT\n  hsts: false\ndomains:\n- domain: statey.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statey-ai/security/statey-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Database
- Agents
- State Management
- Software-as-a-Service
---
