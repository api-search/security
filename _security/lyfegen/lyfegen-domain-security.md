---
description: ''
domains:
- caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: lyfegen.com
  spf: true
hosts:
- cert_expires: Feb 16 10:32:34 2027 GMT
  host: www.lyfegen.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lyfegen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lyfegen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present.'
provider_name: Lyfegen
provider_slug: lyfegen
slug: lyfegen-domain-security
source_filename: lyfegen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lyfegen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:32:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lyfegen.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lyfegen/security/lyfegen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Healthcare
- Software-as-a-Service
- Revenue Cycle
- Data Analytics
---
