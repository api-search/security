---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: farel.io
  spf: true
hosts:
- cert_expires: Feb 15 14:24:01 2027 GMT
  host: farel.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Farel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Farel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Farel
provider_slug: farel
slug: farel-domain-security
source_filename: farel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: farel.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 14:24:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: farel.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farel/security/farel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Airlines
- Aviation
- Passenger Service System
- Reservations
- Travel
- Check-In
- Distribution
- Payments
---
