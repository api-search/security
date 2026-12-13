---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zineps.com
  spf: true
hosts:
- cert_expires: Jan 15 13:57:08 2027 GMT
  host: zineps.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zineps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zineps, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zineps
provider_slug: zineps-com
slug: zineps-com-domain-security
source_filename: zineps-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zineps.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 13:57:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zineps.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zineps-com/security/zineps-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Shipping
- E-Commerce
- Logistics
- Artificial Intelligence
- Returns
- Multi-Carrier
- International Shipping
---
