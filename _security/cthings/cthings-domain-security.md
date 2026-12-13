---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: cthings.co
  spf: true
hosts:
- cert_expires: Jan  8 09:27:08 2027 GMT
  host: docs.orchestra.cthings.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CTHINGS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CTHINGS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CTHINGS
provider_slug: cthings
slug: cthings-domain-security
source_filename: cthings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.orchestra.cthings.co\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  8 09:27:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cthings.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cthings/security/cthings-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- IoT
- Devices
- Connectivity
- Data
- Analytics
- Smart Home
---
