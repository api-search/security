---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: vicatoo.com
  spf: true
hosts:
- cert_expires: Jan 14 13:47:58 2027 GMT
  host: vicatoo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vicatoo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vicatoo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vicatoo
provider_slug: vicatoo-com
slug: vicatoo-com-domain-security
source_filename: vicatoo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vicatoo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 13:47:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vicatoo.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vicatoo-com/security/vicatoo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Travel
- Artificial Intelligence
- Hotel Booking
- Software-as-a-Service
---
