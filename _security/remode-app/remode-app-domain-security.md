---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: remode.app
  spf: true
hosts:
- cert_expires: Feb 21 02:49:28 2027 GMT
  host: remode.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Remode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Remode, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Remode
provider_slug: remode-app
slug: remode-app-domain-security
source_filename: remode-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: remode.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 02:49:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: remode.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/remode-app/security/remode-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fashion
- Shopping
- Artificial Intelligence
- Personalization
- Marketplace
- Company
---
