---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: lohum.com
  spf: true
hosts:
- cert_expires: Jan 31 04:03:07 2027 GMT
  host: lohum.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lohum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lohum, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Lohum
provider_slug: lohum
slug: lohum-domain-security
source_filename: lohum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lohum.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 31 04:03:07 2027 GMT\n  hsts: false\ndomains:\n- domain: lohum.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lohum/security/lohum-domain-security.yml
summary_line: TLSv1.2
tags:
- Cleantech
- Battery Recycling
- Energy Transition
- Sustainability
- Critical Materials
---
