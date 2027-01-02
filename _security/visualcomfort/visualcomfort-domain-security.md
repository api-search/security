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
  domain: visualcomfort.com
  spf: true
hosts:
- cert_expires: Feb  3 11:18:09 2027 GMT
  host: visualcomfort.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Visual Comfort & Co. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Visual Comfort & Co., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Visual Comfort & Co.
provider_slug: visualcomfort
slug: visualcomfort-domain-security
source_filename: visualcomfort-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: visualcomfort.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:18:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: visualcomfort.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/visualcomfort/security/visualcomfort-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Lighting
- Design
- E-Commerce
- Homes
- Premium
---
