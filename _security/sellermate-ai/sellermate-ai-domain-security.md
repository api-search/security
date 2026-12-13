---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: sellermate.ai
  spf: true
hosts:
- cert_expires: Jan 14 11:07:00 2027 GMT
  host: sellermate.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SellerMate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SellerMate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SellerMate
provider_slug: sellermate-ai
slug: sellermate-ai-domain-security
source_filename: sellermate-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sellermate.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 11:07:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sellermate.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sellermate-ai/security/sellermate-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Advertising
- Artificial Intelligence
- Automation
- Amazon
- E-Commerce
---
