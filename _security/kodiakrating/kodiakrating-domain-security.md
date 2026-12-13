---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: true
  domain: kodiakhub.com
  spf: true
hosts:
- cert_expires: Jan 10 22:21:42 2027 GMT
  host: www.kodiakhub.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kodiak Hub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kodiak Hub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kodiak Hub
provider_slug: kodiakrating
slug: kodiakrating-domain-security
source_filename: kodiakrating-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kodiakhub.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 22:21:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kodiakhub.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kodiakrating/security/kodiakrating-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Supplier Management
- Procurement
- Software-as-a-Service
- Artificial Intelligence
- Risk Management
---
