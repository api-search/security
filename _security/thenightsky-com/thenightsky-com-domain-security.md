---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: thenightsky.com
  spf: true
hosts:
- cert_expires: Jan 30 21:51:13 2027 GMT
  host: thenightsky.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Night Sky Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Night Sky, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Night Sky
provider_slug: thenightsky-com
slug: thenightsky-com-domain-security
source_filename: thenightsky-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thenightsky.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 21:51:13 2027 GMT\n  hsts: false\ndomains:\n- domain: thenightsky.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thenightsky-com/security/thenightsky-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Custom Products
- Star Maps
- Jewelry
- Irish
---
