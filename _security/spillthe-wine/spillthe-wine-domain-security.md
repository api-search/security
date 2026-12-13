---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: spillthe.wine
  spf: true
hosts:
- cert_expires: Feb 17 08:55:04 2027 GMT
  host: spillthe.wine
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spill Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spill, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Spill
provider_slug: spillthe-wine
slug: spillthe-wine-domain-security
source_filename: spillthe-wine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spillthe.wine\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:55:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: spillthe.wine\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spillthe-wine/security/spillthe-wine-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Wine
- Travel
- Community
- Platform
- Discovery
- Wine Enthusiasts
---
