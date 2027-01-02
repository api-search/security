---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: ersc.io
  spf: false
hosts:
- cert_expires: Feb  8 19:28:42 2027 GMT
  host: ersc.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: East River Source Control Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for East River Source Control, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: East River Source Control
provider_slug: east-river-source-control
slug: east-river-source-control-domain-security
source_filename: east-river-source-control-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ersc.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:28:42 2027 GMT\n  hsts: false\ndomains:\n- domain: ersc.io\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/east-river-source-control/security/east-river-source-control-domain-security.yml
summary_line: TLSv1.3
tags:
- Version Control
- DevOps
- Cloud
---
