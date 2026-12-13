---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pointerminerals.com
  spf: true
hosts:
- cert_expires: Jan  9 22:40:00 2027 GMT
  host: pointerminerals.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pointer Minerals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pointer Minerals, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pointer Minerals
provider_slug: pointerminerals-com
slug: pointerminerals-com-domain-security
source_filename: pointerminerals-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pointerminerals.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 22:40:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pointerminerals.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pointerminerals-com/security/pointerminerals-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Oil and Gas
- Mineral Rights
- Texas
- Direct Buyer
---
