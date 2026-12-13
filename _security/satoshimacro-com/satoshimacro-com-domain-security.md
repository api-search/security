---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: satoshimacro.com
  spf: true
hosts:
- cert_expires: Jan 11 18:28:33 2027 GMT
  host: satoshimacro.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SatoshiMacro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SatoshiMacro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SatoshiMacro
provider_slug: satoshimacro-com
slug: satoshimacro-com-domain-security
source_filename: satoshimacro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: satoshimacro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 18:28:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: satoshimacro.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/satoshimacro-com/security/satoshimacro-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Trading
- Analysis
- Australia
- Cryptocurrency
---
