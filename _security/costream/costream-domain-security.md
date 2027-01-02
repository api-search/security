---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: costream.ai
  spf: false
hosts:
- cert_expires: Jan 23 03:50:56 2027 GMT
  host: www.costream.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Costream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Costream, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Costream
provider_slug: costream
slug: costream-domain-security
source_filename: costream-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.costream.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:50:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: costream.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/costream/security/costream-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Streaming
- Video
- Real-Time
- Data Platform
- San Francisco
---
