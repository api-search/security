---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: payrent.com
  spf: true
hosts:
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: payrent.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PayRent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayRent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PayRent
provider_slug: payrent-com
slug: payrent-com-domain-security
source_filename: payrent-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: payrent.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: payrent.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/payrent-com/security/payrent-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Property Management
- Payments
- Software-as-a-Service
- Real Estate
- Fintech
---
