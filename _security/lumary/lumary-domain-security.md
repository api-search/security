---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: lumary.com
  spf: true
hosts:
- cert_expires: Jan 30 20:31:16 2027 GMT
  host: lumary.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lumary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lumary, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lumary
provider_slug: lumary
slug: lumary-domain-security
source_filename: lumary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lumary.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 20:31:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lumary.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lumary/security/lumary-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ABA
- Practice Management
- Healthcare
- Software-as-a-Service
- Salesforce
---
