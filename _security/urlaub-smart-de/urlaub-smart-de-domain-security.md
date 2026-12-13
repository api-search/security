---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: urlaub-smart.de
  spf: true
hosts:
- cert_expires: Feb  2 06:05:35 2027 GMT
  host: urlaub-smart.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Urlaub Smart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Urlaub Smart, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Urlaub Smart
provider_slug: urlaub-smart-de
slug: urlaub-smart-de-domain-security
source_filename: urlaub-smart-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: urlaub-smart.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 06:05:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: urlaub-smart.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/urlaub-smart-de/security/urlaub-smart-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Holiday Planner
- Germany
- Austria
- Switzerland
---
