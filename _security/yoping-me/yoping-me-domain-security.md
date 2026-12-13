---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-29'
    index:
    - alpn:
      - h2
      - http/1.1
      target: yoping.me
    published: true
  dnssec: true
  domain: yoping.me
  spf: true
hosts:
- cert_expires: Feb 19 06:33:35 2027 GMT
  host: yoping.me
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: YoPingMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YoPingMe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: YoPingMe
provider_slug: yoping-me
slug: yoping-me-domain-security
source_filename: yoping-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yoping.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 06:33:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: yoping.me\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: true\n    index:\n    - target: yoping.me\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/yoping-me/security/yoping-me-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Monitoring
- Uptime
- Free
- Web
- Software-as-a-Service
---
