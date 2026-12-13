---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: aframebrands.com
  spf: true
hosts:
- cert_expires: Feb  9 16:32:58 2027 GMT
  host: aframebrands.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: A-Frame Brands Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for A-Frame Brands, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: A-Frame Brands
provider_slug: a-frame
slug: a-frame-domain-security
source_filename: a-frame-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aframebrands.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 16:32:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aframebrands.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a-frame/security/a-frame-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consumer
- Consumer Packaged Goods
- Personal Care
- Beauty
- Brand Incubator
- Retail
---
