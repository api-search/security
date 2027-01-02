---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: industrialnext.ai
  spf: true
hosts:
- cert_expires: Mar 11 13:23:59 2027 GMT
  host: www.industrialnext.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Industrial Next Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Industrial Next, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Industrial Next
provider_slug: industrial-next
slug: industrial-next-domain-security
source_filename: industrial-next-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.industrialnext.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 13:23:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: industrialnext.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/industrial-next/security/industrial-next-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Manufacturing
- Work Cells
- Simulation
- Foundation Models
---
