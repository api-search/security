---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wedding-seat.com
  spf: false
hosts:
- cert_expires: Feb 24 19:39:21 2027 GMT
  host: wedding-seat.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wedding Seat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wedding Seat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Wedding Seat
provider_slug: wedding-seat-com
slug: wedding-seat-com-domain-security
source_filename: wedding-seat-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wedding-seat.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 19:39:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wedding-seat.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wedding-seat-com/security/wedding-seat-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Wedding
- Planning
- Seating
- Guests
- Budgets
---
