---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: kredivo.id
  spf: false
hosts:
- cert_expires: Jan 29 17:30:19 2027 GMT
  host: kredivo.id
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kredivo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kredivo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Kredivo
provider_slug: kredivo-id
slug: kredivo-id-domain-security
source_filename: kredivo-id-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kredivo.id\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:30:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kredivo.id\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kredivo-id/security/kredivo-id-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Fintech
- Payments
- Credit
- Indonesia
- Consumer
---
