---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: streamscanner.net
  spf: false
hosts:
- cert_expires: Jan 24 13:06:53 2027 GMT
  host: streamscanner.net
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StreamScanner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StreamScanner, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: StreamScanner
provider_slug: streamscanner-net
slug: streamscanner-net-domain-security
source_filename: streamscanner-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: streamscanner.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 13:06:53 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: streamscanner.net\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/streamscanner-net/security/streamscanner-net-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Twitch
- Analytics
- Streamer
- Dashboards
- Event Sub
---
