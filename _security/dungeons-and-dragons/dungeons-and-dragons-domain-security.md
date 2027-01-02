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
  domain: dnd5eapi.co
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 01:34:12 2027 GMT
  host: www.dnd5eapi.co
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dungeons and Dragons Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dungeons and Dragons, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Dungeons and Dragons
provider_slug: dungeons-and-dragons
slug: dungeons-and-dragons-domain-security
source_filename: dungeons-and-dragons-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dnd5eapi.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 01:34:12 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: dnd5eapi.co\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dungeons-and-dragons/security/dungeons-and-dragons-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Public APIs
- Gaming
- Tabletop Games
---
