---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: spelunking.ai
  spf: true
hosts:
- cert_expires: Jan 30 15:33:01 2027 GMT
  host: spelunking.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spelunking.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spelunking.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Spelunking.ai
provider_slug: spelunking-ai
slug: spelunking-ai-domain-security
source_filename: spelunking-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spelunking.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:33:01 2027 GMT\n  hsts: false\ndomains:\n- domain: spelunking.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spelunking-ai/security/spelunking-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Agents
- Platform
- Safety
- Community
---
