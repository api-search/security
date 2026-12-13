---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: tria.ro
  spf: true
hosts:
- cert_expires: Jan  9 13:39:19 2027 GMT
  host: tria.ro
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tria Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tria, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tria
provider_slug: tria-ro
slug: tria-ro-domain-security
source_filename: tria-ro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tria.ro\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 13:39:19 2027 GMT\n  hsts: null\ndomains:\n- domain: tria.ro\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tria-ro/security/tria-ro-domain-security.yml
summary_line: TLSv1.3
tags:
- Travel
- Discovery
- Romania
- Location
- Platform
---
