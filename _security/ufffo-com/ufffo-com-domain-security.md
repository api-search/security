---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: ufffo.com
  spf: true
hosts:
- cert_expires: Feb 23 02:43:01 2027 GMT
  host: ufffo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UFFFO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UFFFO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: UFFFO
provider_slug: ufffo-com
slug: ufffo-com-domain-security
source_filename: ufffo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ufffo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 02:43:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ufffo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ufffo-com/security/ufffo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Gaming
- Artificial Intelligence
- Turn-based
- Free-to-Play
- Strategy
---
