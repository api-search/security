---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: tawk.to
  spf: true
hosts:
- cert_expires: Nov 28 17:14:03 2026 GMT
  host: tawk.to
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tawk.to Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tawk.to, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tawk.to
provider_slug: tawk-to
slug: tawk-to-domain-security
source_filename: tawk-to-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tawk.to\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Nov 28 17:14:03 2026 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: tawk.to\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/tawk-to/security/tawk-to-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Live Chat
- Customer Service
- Free Software
- Developer Tools
---
