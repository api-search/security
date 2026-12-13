---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: material.one
  spf: true
hosts:
- cert_expires: Jan 26 17:54:46 2027 GMT
  host: material.one
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: material.one Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for material.one, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: material.one
provider_slug: material-one
slug: material-one-domain-security
source_filename: material-one-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: material.one\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 17:54:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: material.one\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/material-one/security/material-one-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Automotive
- Supply Chain
- Digital Platform
- Compliance
---
