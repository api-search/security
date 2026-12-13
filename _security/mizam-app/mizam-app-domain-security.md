---
description: ''
domains:
- caa: []
  dmarc: false
  dnssec: false
  domain: mizam.app
  spf: true
hosts:
- cert_expires: Jan 16 14:03:06 2027 GMT
  host: mizam.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mizam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mizam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Mizam
provider_slug: mizam-app
slug: mizam-app-domain-security
source_filename: mizam-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mizam.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 14:03:06 2027 GMT\n  hsts: false\ndomains:\n- domain: mizam.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n"
source_yaml_url: https://artifacts.apis.io/mizam-app/security/mizam-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Restaurant
- QR Menu
- Digital Menu
- Ordering
- Software-as-a-Service
---
