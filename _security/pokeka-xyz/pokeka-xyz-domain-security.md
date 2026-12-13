---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pokeka.xyz
  spf: true
hosts:
- cert_expires: Jan 19 15:40:07 2027 GMT
  host: pokeka.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: POKEKA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for POKEKA, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: POKEKA
provider_slug: pokeka-xyz
slug: pokeka-xyz-domain-security
source_filename: pokeka-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pokeka.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:40:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pokeka.xyz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pokeka-xyz/security/pokeka-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Data
- Markets
- Pokémon
- Cards
---
