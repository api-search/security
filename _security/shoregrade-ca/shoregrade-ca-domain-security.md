---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: shoregrade.ca
  spf: true
hosts:
- cert_expires: Jan  5 14:51:30 2027 GMT
  host: shoregrade.ca
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ShoreGrade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShoreGrade, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ShoreGrade
provider_slug: shoregrade-ca
slug: shoregrade-ca-domain-security
source_filename: shoregrade-ca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shoregrade.ca\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 14:51:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: shoregrade.ca\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shoregrade-ca/security/shoregrade-ca-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Local Business Directory
- Customer Reviews
- Quote Requests
- AI Connector
- Ontario
---
