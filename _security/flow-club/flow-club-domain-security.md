---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: flow.club
  spf: true
hosts:
- cert_expires: Jan 27 14:14:16 2027 GMT
  host: www.flow.club
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flow Club Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flow Club, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Flow Club
provider_slug: flow-club
slug: flow-club-domain-security
source_filename: flow-club-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flow.club\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:14:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flow.club\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flow-club/security/flow-club-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Virtual Coworking
- Body Doubling
- Productivity
- Focus
- ADHD
- Remote Work
---
