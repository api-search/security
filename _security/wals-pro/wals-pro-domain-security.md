---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: wals.pro
  spf: true
hosts:
- cert_expires: Jan  8 00:34:03 2027 GMT
  host: wals.pro
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: wals.pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for wals.pro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: wals.pro
provider_slug: wals-pro
slug: wals-pro-domain-security
source_filename: wals-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wals.pro\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 00:34:03 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: wals.pro\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wals-pro/security/wals-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- ERP Integration
- weclapp Partner
- Plugins
---
