---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: gapask.com
  spf: true
hosts:
- cert_expires: Feb 11 12:15:51 2027 GMT
  host: www.gapask.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gapask Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gapask, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Gapask
provider_slug: gapask
slug: gapask-domain-security
source_filename: gapask-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gapask.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:15:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: gapask.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gapask/security/gapask-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
---
