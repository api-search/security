---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: thehillkinabalu.com
  spf: false
hosts:
- cert_expires: Jan 29 21:55:28 2027 GMT
  host: thehillkinabalu.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Hill Kinabalu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Hill Kinabalu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: The Hill Kinabalu
provider_slug: thehillkinabalu-com
slug: thehillkinabalu-com-domain-security
source_filename: thehillkinabalu-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thehillkinabalu.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:55:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: thehillkinabalu.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thehillkinabalu-com/security/thehillkinabalu-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hospitality
- Accommodation
- Malaysia
- Tourism
- Mountain Stay
---
