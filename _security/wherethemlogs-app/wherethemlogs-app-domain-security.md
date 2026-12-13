---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wherethemlogs.app
  spf: false
hosts:
- cert_expires: Feb  6 09:06:07 2027 GMT
  host: wherethemlogs.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Where Them Logs App Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Where Them Logs App, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Where Them Logs App
provider_slug: wherethemlogs-app
slug: wherethemlogs-app-domain-security
source_filename: wherethemlogs-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wherethemlogs.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 09:06:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wherethemlogs.app\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wherethemlogs-app/security/wherethemlogs-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Logging
- Search
- Windows
- macOS
- Linux
- Open Source
---
