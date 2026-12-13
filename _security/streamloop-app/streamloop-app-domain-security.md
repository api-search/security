---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: streamloop.app
  spf: true
hosts:
- cert_expires: Feb 22 20:49:50 2027 GMT
  host: streamloop.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Streamloop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Streamloop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Streamloop
provider_slug: streamloop-app
slug: streamloop-app-domain-security
source_filename: streamloop-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: streamloop.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 20:49:50 2027 GMT\n  hsts: false\ndomains:\n- domain: streamloop.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/streamloop-app/security/streamloop-app-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Streaming
- Video
- Multistreaming
- Live
- Software-as-a-Service
---
