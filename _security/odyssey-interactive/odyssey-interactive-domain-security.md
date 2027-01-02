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
  domain: odysseyinteractive.gg
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 11:43:46 2027 GMT
  host: www.odysseyinteractive.gg
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Odyssey Interactive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Odyssey Interactive, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Odyssey Interactive
provider_slug: odyssey-interactive
slug: odyssey-interactive-domain-security
source_filename: odyssey-interactive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.odysseyinteractive.gg\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 11:43:46 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: odysseyinteractive.gg\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/odyssey-interactive/security/odyssey-interactive-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Gaming
- Video Games
- Game Development
- Esports
- Entertainment
- Free-to-Play
---
