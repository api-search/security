---
description: ''
domains:
- caa: []
  dmarc: true
  dns_aid:
    agents: []
    checked: '2026-11-30'
    index:
    - alpn:
      - h2
      - http/1.1
      target: saitro.com
    published: true
  dnssec: false
  domain: saitro.com
  spf: true
hosts:
- cert_expires: May 21 23:59:59 2027 GMT
  host: saitro.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Saitro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Saitro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present.'
provider_name: Saitro
provider_slug: saitro
slug: saitro-domain-security
source_filename: saitro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saitro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: saitro.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dns_aid:\n    checked: '2026-11-30'\n    published: true\n    index:\n    - target: saitro.com\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/saitro/security/saitro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
