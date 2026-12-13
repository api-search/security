---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: true
  domain: qrtracer.io
  spf: true
hosts:
- cert_expires: Jan  6 03:57:17 2027 GMT
  host: qrtracer.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QRtracer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QRtracer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: QRtracer
provider_slug: qrtracer-io
slug: qrtracer-io-domain-security
source_filename: qrtracer-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qrtracer.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 03:57:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qrtracer.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qrtracer-io/security/qrtracer-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- QR Codes
- Tracking
- Analytics
- Software-as-a-Service
- Marketing
---
