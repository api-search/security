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
  domain: mach-ai.com
  spf: true
hosts:
- cert_expires: Jan 21 20:55:04 2027 GMT
  host: mach-ai.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mach Ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mach Ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mach Ai
provider_slug: mach-ai
slug: mach-ai-domain-security
source_filename: mach-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mach-ai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:55:04 2027 GMT\n  hsts: null\ndomains:\n- domain: mach-ai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mach-ai/security/mach-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
