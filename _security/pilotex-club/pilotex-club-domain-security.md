---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pilotex.club
  spf: false
hosts:
- cert_expires: Feb  3 01:30:54 2027 GMT
  host: pilotex.club
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pilotex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pilotex, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Pilotex
provider_slug: pilotex-club
slug: pilotex-club-domain-security
source_filename: pilotex-club-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pilotex.club\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 01:30:54 2027 GMT\n  hsts: false\ndomains:\n- domain: pilotex.club\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pilotex-club/security/pilotex-club-domain-security.yml
summary_line: TLSv1.3
tags:
- Finance
- Trading
- Perpetuals
- Cryptocurrency
- Private
---
