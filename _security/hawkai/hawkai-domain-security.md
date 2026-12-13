---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: hawkai.com
  spf: false
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: hawkai.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hawkai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hawkai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Hawkai
provider_slug: hawkai
slug: hawkai-domain-security
source_filename: hawkai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hawkai.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: hawkai.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hawkai/security/hawkai-domain-security.yml
summary_line: TLSv1.2
tags:
- Monetary Policy
- Real-Time Transcription
---
