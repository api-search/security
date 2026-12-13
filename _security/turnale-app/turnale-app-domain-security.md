---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: turnale.app
  spf: false
hosts:
- cert_expires: Dec 30 20:09:50 2026 GMT
  host: turnale.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Turnale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Turnale, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Turnale
provider_slug: turnale-app
slug: turnale-app-domain-security
source_filename: turnale-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: turnale.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 20:09:50 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: turnale.app\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turnale-app/security/turnale-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Artificial Intelligence
- Sports
- Tournament
- Management
- Automation
---
