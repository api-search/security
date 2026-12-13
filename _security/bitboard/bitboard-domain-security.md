---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: bitboard.work
  spf: true
hosts:
- cert_expires: Feb 27 16:29:07 2027 GMT
  host: bitboard.work
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BitBoard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BitBoard, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BitBoard
provider_slug: bitboard
slug: bitboard-domain-security
source_filename: bitboard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitboard.work\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 16:29:07 2027 GMT\n  hsts: false\ndomains:\n- domain: bitboard.work\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitboard/security/bitboard-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Healthcare
- Automation
- Agents
- Software-as-a-Service
---
