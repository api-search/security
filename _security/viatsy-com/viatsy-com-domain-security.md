---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-28'
    index:
    - alpn:
      - h2
      target: viatsy.com
    published: true
  dnssec: true
  domain: viatsy.com
  spf: true
hosts:
- cert_expires: Feb 11 03:07:36 2027 GMT
  host: viatsy.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Viatsy Travel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Viatsy Travel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Viatsy Travel
provider_slug: viatsy-com
slug: viatsy-com-domain-security
source_filename: viatsy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: viatsy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:07:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: viatsy.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: true\n    index:\n    - target: viatsy.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/viatsy-com/security/viatsy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Travel
- Tours
- Asia
- Group Trips
---
