---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: roomexpert.com
  spf: false
hosts:
- cert_expires: Jan  6 20:18:43 2027 GMT
  host: roomexpert.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RoomExpert Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RoomExpert, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: RoomExpert
provider_slug: roomexpert-com
slug: roomexpert-com-domain-security
source_filename: roomexpert-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roomexpert.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 20:18:43 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: roomexpert.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roomexpert-com/security/roomexpert-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Travel
- Hospitality
- Reviews
- Data Aggregation
- Loyalty
---
