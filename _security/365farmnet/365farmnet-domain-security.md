---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: 365farmnet.com
  spf: true
hosts:
- cert_expires: Dec 30 09:42:46 2026 GMT
  host: www.365farmnet.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 365FarmNet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 365FarmNet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: 365FarmNet
provider_slug: 365farmnet
slug: 365farmnet-domain-security
source_filename: 365farmnet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.365farmnet.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 09:42:46 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: 365farmnet.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/365farmnet/security/365farmnet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agriculture
- Farm Management
- Software
- Data Analytics
- Compliance
---
