---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: smartmoney77.com
  spf: true
hosts:
- cert_expires: Jan 20 17:29:50 2027 GMT
  host: smartmoney77.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Smart Money Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smart Money, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Smart Money
provider_slug: smartmoney77-com
slug: smartmoney77-com-domain-security
source_filename: smartmoney77-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartmoney77.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 17:29:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: smartmoney77.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartmoney77-com/security/smartmoney77-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Calculator
- Personal Finance
- Education
---
