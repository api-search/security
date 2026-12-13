---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: pointsorcash.app
  spf: true
hosts:
- cert_expires: Jan 30 06:20:59 2027 GMT
  host: pointsorcash.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Points or Cash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Points or Cash, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Points or Cash
provider_slug: pointsorcash
slug: pointsorcash-domain-security
source_filename: pointsorcash-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pointsorcash.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 06:20:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pointsorcash.app\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pointsorcash/security/pointsorcash-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Travel
- Points
- Cash
- Rewards
---
