---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: nextgenclearing.com
  spf: true
hosts:
- cert_expires: Jan  3 00:08:43 2027 GMT
  host: www.nextgenclearing.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nextgen Clearing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nextgen Clearing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nextgen Clearing
provider_slug: nextgen-clearing
slug: nextgen-clearing-domain-security
source_filename: nextgen-clearing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nextgenclearing.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 00:08:43 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: nextgenclearing.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nextgen-clearing/security/nextgen-clearing-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Services
- Data Clearing
- Mobile Operators
- Telecommunications
---
