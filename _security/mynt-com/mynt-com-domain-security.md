---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: mynt.com.ph
  spf: false
hosts:
- cert_expires: Jan 15 17:37:58 2027 GMT
  host: mynt.com.ph
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mynt Com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mynt Com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Mynt Com
provider_slug: mynt-com
slug: mynt-com-domain-security
source_filename: mynt-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mynt.com.ph\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 17:37:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mynt.com.ph\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mynt-com/security/mynt-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Fintech
- Payments
- Mobile Wallet
- Philippines
---
