---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: jewelrybysweetpea.com
  spf: true
hosts:
- cert_expires: Feb 10 15:18:55 2027 GMT
  host: jewelrybysweetpea.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jewelry by Sweet Pea Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jewelry by Sweet Pea, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Jewelry by Sweet Pea
provider_slug: jewelrybysweetpea-com
slug: jewelrybysweetpea-com-domain-security
source_filename: jewelrybysweetpea-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jewelrybysweetpea.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:18:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jewelrybysweetpea.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/jewelrybysweetpea-com/security/jewelrybysweetpea-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Jewelry
- E-Commerce
- Retail
- Fine Jewelry
- Family Owned
---
