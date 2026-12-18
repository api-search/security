---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: hellometer.io
  spf: true
hosts:
- cert_expires: Mar  4 22:45:43 2027 GMT
  host: hellometer.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hellometer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hellometer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hellometer
provider_slug: hellometer
slug: hellometer-domain-security
source_filename: hellometer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hellometer.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:45:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hellometer.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hellometer/security/hellometer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Restaurants
- Quick Service Restaurants
- Computer Vision
- Artificial Intelligence
- Video Analytics
- Drive-Thru
- Loss Prevention
- Operations
---
