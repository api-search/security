---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: raenest.com
  spf: true
hosts:
- cert_expires: Feb  9 22:13:08 2027 GMT
  host: www.raenest.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  6 15:47:25 2027 GMT
  host: help.raenest.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Raenest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Raenest, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Raenest
provider_slug: raenest
slug: raenest-domain-security
source_filename: raenest-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.raenest.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:13:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.raenest.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 15:47:25 2027 GMT\n  hsts: false\ndomains:\n- domain: raenest.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/raenest/security/raenest-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Multi-Currency
- Cross-Border Payments
- Virtual Cards
- Invoicing
- Africa
---
