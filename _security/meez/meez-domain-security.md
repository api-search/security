---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: meez.io
  spf: true
hosts:
- cert_expires: Mar  9 22:01:39 2027 GMT
  host: meez.io
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Meezio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meezio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Meezio
provider_slug: meez
slug: meez-domain-security
source_filename: meez-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: meez.io\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  9 22:01:39 2027 GMT\n  hsts: false\ndomains:\n- domain: meez.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meez/security/meez-domain-security.yml
summary_line: TLSv1.2
tags:
- French
- Software Development
- Digital Transformation
- Consulting
---
