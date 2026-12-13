---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-28'
    index:
    - alpn:
      - h2
      target: ida.washinmura.jp
    published: true
  dnssec: true
  domain: washinmura.jp
  spf: true
hosts:
- cert_expires: Jan  3 10:19:33 2027 GMT
  host: washinmura.jp
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 和心村 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 和心村, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: 和心村
provider_slug: washinmura-jp
slug: washinmura-jp-domain-security
source_filename: washinmura-jp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: washinmura.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 10:19:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: washinmura.jp\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: true\n    index:\n    - target: ida.washinmura.jp\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/washinmura-jp/security/washinmura-jp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Hospitality
- Travel
- Japan
- Rural
---
