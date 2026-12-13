---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: hammerspace.com
  spf: true
hosts:
- cert_expires: Jan  4 20:13:42 2027 GMT
  host: hammerspace.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hammerspace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hammerspace, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hammerspace
provider_slug: hammerspace4936
slug: hammerspace4936-domain-security
source_filename: hammerspace4936-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hammerspace.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 20:13:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hammerspace.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hammerspace4936/security/hammerspace4936-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Storage
- Data Management
- Artificial Intelligence
- High Performance Computing
- Hybrid Cloud
---
