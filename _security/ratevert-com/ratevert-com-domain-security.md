---
api_specs:
- filename: ratevert-com-openapi.json
  format: json
  label: Ratevert Public API
  slug: ratevert-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ratevert-com/openapi/ratevert-com-openapi.json
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-11-22'
    index:
    - alpn:
      - h2
      - h3
      target: ratevert.com
    published: true
  dnssec: true
  domain: ratevert.com
  spf: true
hosts:
- cert_expires: Feb  7 03:36:29 2027 GMT
  host: ratevert.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ratevert Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ratevert, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Ratevert
provider_slug: ratevert-com
slug: ratevert-com-domain-security
source_filename: ratevert-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ratevert.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 03:36:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ratevert.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: true\n    index:\n    - target: ratevert.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/ratevert-com/security/ratevert-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Currency Conversion
- Exchange Rate Board
- Price Scanner
- Google Sheets Add‑on
- Foreign Exchange
- Cryptocurrency
---
