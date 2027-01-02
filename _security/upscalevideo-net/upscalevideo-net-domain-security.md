---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: upscalevideo.net
  spf: true
hosts:
- cert_expires: Feb 25 09:42:50 2027 GMT
  host: upscalevideo.net
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Upscale Video Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upscale Video, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Upscale Video
provider_slug: upscalevideo-net
slug: upscalevideo-net-domain-security
source_filename: upscalevideo-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upscalevideo.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 09:42:50 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: upscalevideo.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upscalevideo-net/security/upscalevideo-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video Restoration
- Upscaling
---
