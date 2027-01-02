---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: sll.co.kr
  spf: true
hosts:
- cert_expires: Apr  2 02:21:31 2027 GMT
  host: sll.co.kr
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sll Co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sll Co, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Sll Co
provider_slug: sll-co
slug: sll-co-domain-security
source_filename: sll-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sll.co.kr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 02:21:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sll.co.kr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sll-co/security/sll-co-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Media
- Entertainment
- Content Production
- South Korea
---
