---
api_specs:
- filename: qrcode-pub-api-openapi.json
  format: json
  label: QRCode.Pub tools for agents Api API
  slug: qrcode-pub-tools-for-agents-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrcode-pub/openapi/_original/qrcode-pub-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qrcode.pub
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 09:53:30 2027 GMT
  host: qrcode.pub
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QRCode.Pub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QRCode.Pub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: QRCode.Pub
provider_slug: qrcode-pub
slug: qrcode-pub-domain-security
source_filename: qrcode-pub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qrcode.pub\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 09:53:30 2027 GMT\n  hsts: false\ndomains:\n- domain: qrcode.pub\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qrcode-pub/security/qrcode-pub-domain-security.yml
summary_line: TLSv1.3
tags:
- QR Codes
- Dynamic
- Marketing
- Software-as-a-Service
---
