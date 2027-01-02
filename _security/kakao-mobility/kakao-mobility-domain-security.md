---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: kakaomobility.com
  spf: true
hosts:
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: kakaomobility.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kakao Mobility Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kakao Mobility, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kakao Mobility
provider_slug: kakao-mobility
slug: kakao-mobility-domain-security
source_filename: kakao-mobility-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kakaomobility.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kakaomobility.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kakao-mobility/security/kakao-mobility-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Mobility
- Artificial Intelligence
- Transportation
- Platform
---
