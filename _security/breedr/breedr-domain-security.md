---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: breedr.co
  spf: true
hosts:
- cert_expires: Jan 23 06:18:20 2027 GMT
  host: www.breedr.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Breedr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Breedr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Breedr
provider_slug: breedr
slug: breedr-domain-security
source_filename: breedr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.breedr.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 06:18:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: breedr.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/breedr/security/breedr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agriculture
- Livestock
- Cattle Management
- Precision Farming
- Supply Chain
- Agtech
---
