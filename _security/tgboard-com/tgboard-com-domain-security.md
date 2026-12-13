---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: tgboard.com
  spf: false
hosts:
- cert_expires: Jan 11 20:02:26 2027 GMT
  host: tgboard.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TGBoard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TGBoard, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: TGBoard
provider_slug: tgboard-com
slug: tgboard-com-domain-security
source_filename: tgboard-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tgboard.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 20:02:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tgboard.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tgboard-com/security/tgboard-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Telegram
- Catalog
- Channels
- Bots
- Mini Apps
- Sticker Packs
---
