---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cultofthenorth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- host: www.cultofthenorth.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cult of the North Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cult of the North, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Cult of the North
provider_slug: cult-of-the-north
slug: cult-of-the-north-domain-security
source_filename: cult-of-the-north-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cultofthenorth.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cultofthenorth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cult-of-the-north/security/cult-of-the-north-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Video Games
- Game Studio
- Game Development
- Multiplayer
- PvP
- Gaming
- Sweden
- Unreal Engine
---
