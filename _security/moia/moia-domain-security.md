---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: moia.io
  spf: true
hosts:
- cert_expires: Jan 22 21:25:42 2027 GMT
  host: www.moia.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  4 23:41:07 2027 GMT
  host: help.moia.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MOIA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MOIA, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MOIA
provider_slug: moia
slug: moia-domain-security
source_filename: moia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.moia.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 21:25:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.moia.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:41:07 2027 GMT\n  hsts: null\ndomains:\n- domain: moia.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moia/security/moia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Autonomous Mobility
- Ridepooling
- Transportation
- Cities
- Software
---
