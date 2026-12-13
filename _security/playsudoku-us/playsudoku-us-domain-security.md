---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: playsudoku.us
  spf: false
hosts:
- cert_expires: Jan 20 18:18:22 2027 GMT
  host: playsudoku.us
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PlaySudoku.us Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlaySudoku.us, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: PlaySudoku.us
provider_slug: playsudoku-us
slug: playsudoku-us-domain-security
source_filename: playsudoku-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: playsudoku.us\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:18:22 2027 GMT\n  hsts: false\ndomains:\n- domain: playsudoku.us\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playsudoku-us/security/playsudoku-us-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Games
- Puzzle
- Entertainment
- Free
- Online
---
