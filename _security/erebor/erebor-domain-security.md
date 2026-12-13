---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: erebor.bank
  spf: true
hosts:
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: erebor.bank
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 23 11:47:46 2027 GMT
  host: developer.erebor.bank
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 20 00:09:48 2027 GMT
  host: api.erebor.bank
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Erebor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Erebor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Erebor
provider_slug: erebor
slug: erebor-domain-security
source_filename: erebor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: erebor.bank\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.erebor.bank\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 11:47:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.erebor.bank\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 00:09:48 2027 GMT\n  hsts: null\ndomains:\n- domain: erebor.bank\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/erebor/security/erebor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Banking
- Digital Bank
- Stablecoins
- Cryptocurrency
- Payments
- Financial Services
---
