---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: sortition.dk
  spf: false
hosts:
- cert_expires: Feb 19 13:12:53 2027 GMT
  host: sortition.dk
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sortition Foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sortition Foundation, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Sortition Foundation
provider_slug: sortition-dk
slug: sortition-dk-domain-security
source_filename: sortition-dk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sortition.dk\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 19 13:12:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sortition.dk\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sortition-dk/security/sortition-dk-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC
tags:
- Democracy
- Citizen Assembly
- Random Selection
- Denmark
- Non-Profit
---
