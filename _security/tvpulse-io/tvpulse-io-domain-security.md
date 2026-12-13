---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: tvpulse.io
  spf: false
hosts:
- cert_expires: Jan 16 10:18:12 2027 GMT
  host: tvpulse.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TVPulse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TVPulse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: TVPulse
provider_slug: tvpulse-io
slug: tvpulse-io-domain-security
source_filename: tvpulse-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tvpulse.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 10:18:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tvpulse.io\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tvpulse-io/security/tvpulse-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- TV-Analytics
- Japan
- Media
- MCP
---
