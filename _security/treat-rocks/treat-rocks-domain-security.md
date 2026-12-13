---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: treat.rocks
  spf: true
hosts:
- cert_expires: Jan  8 01:21:43 2027 GMT
  host: treat.rocks
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Treat.rocks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Treat.rocks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Treat.rocks
provider_slug: treat-rocks
slug: treat-rocks-domain-security
source_filename: treat-rocks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: treat.rocks\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 01:21:43 2027 GMT\n  hsts: false\ndomains:\n- domain: treat.rocks\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/treat-rocks/security/treat-rocks-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Digital
- Novelty
- Tokens
- Rock
---
