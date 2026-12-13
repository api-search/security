---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: superpowers.tools
  spf: false
hosts:
- cert_expires: Jan  6 16:26:30 2027 GMT
  host: superpowers.tools
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Superpowers.tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superpowers.tools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Superpowers.tools
provider_slug: superpowers-tools
slug: superpowers-tools-domain-security
source_filename: superpowers-tools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: superpowers.tools\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 16:26:30 2027 GMT\n  hsts: false\ndomains:\n- domain: superpowers.tools\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superpowers-tools/security/superpowers-tools-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Agents
- DATA LOOKUP
- Compliance
- Legal Research
- Finance
---
