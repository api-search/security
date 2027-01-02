---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: jtc.center
  spf: true
hosts:
- cert_expires: Jan 19 00:38:32 2027 GMT
  host: jtc.center
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Japan Trading Card Center Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Japan Trading Card Center, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Japan Trading Card Center
provider_slug: japan-trading-card-center
slug: japan-trading-card-center-domain-security
source_filename: japan-trading-card-center-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jtc.center\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 00:38:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: jtc.center\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/japan-trading-card-center/security/japan-trading-card-center-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Trading Cards
- Gaming
- Japan
- Online Marketplace
---
