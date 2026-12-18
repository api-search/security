---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: true
  domain: diode.computer
  spf: true
hosts:
- cert_expires: Feb 21 05:19:58 2027 GMT
  host: www.diode.computer
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  7 00:30:57 2027 GMT
  host: build.diode.computer
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Diode Computers, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Diode Computers, Inc., probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Diode Computers, Inc.
provider_slug: diode-computers-inc
slug: diode-computers-inc-domain-security
source_filename: diode-computers-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.diode.computer\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 05:19:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: build.diode.computer\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:30:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: diode.computer\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/diode-computers-inc/security/diode-computers-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Hardware
- Electronics
- Circuit Boards
- PCB Design
- Manufacturing
- Artificial Intelligence
- Developer Tools
---
