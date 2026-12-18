---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: juicymarbles.com
  spf: true
hosts:
- cert_expires: Jan 26 09:17:04 2027 GMT
  host: juicymarbles.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Juicy Marbles Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Juicy Marbles, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Juicy Marbles
provider_slug: juicy-marbles
slug: juicy-marbles-domain-security
source_filename: juicy-marbles-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: juicymarbles.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 09:17:04 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: juicymarbles.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/juicy-marbles/security/juicy-marbles-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Food
- Plant-Based Meat
- Consumer Packaged Goods
- E-Commerce
- Shopify
- Y Combinator
---
