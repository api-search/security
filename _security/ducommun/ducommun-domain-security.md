---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: ducommun.com
  spf: true
hosts:
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: www.ducommun.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- host: developer.ducommun.com
  https: false
- host: api.ducommun.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ducommun Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ducommun, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ducommun
provider_slug: ducommun
slug: ducommun-domain-security
source_filename: ducommun-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ducommun.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: false\n- host: developer.ducommun.com\n  https: false\n- host: api.ducommun.com\n  https: false\ndomains:\n- domain: ducommun.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ducommun/security/ducommun-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Aerospace
- Defense
- Manufacturing
- Electronics
- Industrial
---
