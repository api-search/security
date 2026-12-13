---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: air-trunk.net
  spf: true
hosts:
- cert_expires: Feb 21 04:28:00 2027 GMT
  host: air-trunk.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Air Trunk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Air Trunk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Air Trunk
provider_slug: air-trunk
slug: air-trunk-domain-security
source_filename: air-trunk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: air-trunk.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 04:28:00 2027 GMT\n  hsts: false\ndomains:\n- domain: air-trunk.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/air-trunk/security/air-trunk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Storage
- Logistics
- On-Demand
- Portable
---
