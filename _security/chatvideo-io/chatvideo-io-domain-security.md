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
  domain: chatvideo.io
  spf: true
hosts:
- cert_expires: Feb 22 12:48:36 2027 GMT
  host: chatvideo.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ChatVideo.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChatVideo.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ChatVideo.io
provider_slug: chatvideo-io
slug: chatvideo-io-domain-security
source_filename: chatvideo-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chatvideo.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 12:48:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: chatvideo.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chatvideo-io/security/chatvideo-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video
- Avatars
- Platform
- Software-as-a-Service
- Company
---
