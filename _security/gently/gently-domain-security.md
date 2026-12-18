---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: gently.co.id
  spf: true
hosts:
- cert_expires: Jan 28 20:04:49 2027 GMT
  host: gently.co.id
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gently Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gently, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Gently
provider_slug: gently
slug: gently-domain-security
source_filename: gently-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gently.co.id\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:04:49 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: gently.co.id\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gently/security/gently-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Baby Care
- Personal Care
- Consumer Goods
- E-Commerce
- Indonesia
---
