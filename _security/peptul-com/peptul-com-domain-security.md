---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: peptul.com
  spf: false
hosts:
- cert_expires: Dec 23 19:21:23 2026 GMT
  host: peptul.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Peptul Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peptul, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Peptul
provider_slug: peptul-com
slug: peptul-com-domain-security
source_filename: peptul-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peptul.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 23 19:21:23 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: peptul.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peptul-com/security/peptul-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Peptides
- Research
- Tools
- Vendor Reviews
- Biotechnology
---
