---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: lootmogul.com
  spf: false
hosts:
- cert_expires: Jan 20 18:01:55 2027 GMT
  host: lootmogul.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LootMogul Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LootMogul, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: LootMogul
provider_slug: lootmogul
slug: lootmogul-domain-security
source_filename: lootmogul-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lootmogul.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:01:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lootmogul.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lootmogul/security/lootmogul-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Sports
- Sponsorship
- B2B
- Artificial Intelligence
---
