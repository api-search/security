---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: qrcode.io
  spf: true
hosts:
- cert_expires: Jan 17 04:43:57 2027 GMT
  host: qrcode.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QRCode.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QRCode.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: QRCode.io
provider_slug: qrcode-io
slug: qrcode-io-domain-security
source_filename: qrcode-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qrcode.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 04:43:57 2027 GMT\n  hsts: false\ndomains:\n- domain: qrcode.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qrcode-io/security/qrcode-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- QR Codes
- Generator
- Free
- Dynamic
- Static
---
