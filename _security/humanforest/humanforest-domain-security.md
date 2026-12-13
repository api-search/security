---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: humanforest.co.jp
  spf: true
hosts:
- cert_expires: Jan  5 02:30:06 2027 GMT
  host: humanforest.co.jp
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Humanforest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Humanforest, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Humanforest
provider_slug: humanforest
slug: humanforest-domain-security
source_filename: humanforest-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: humanforest.co.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 02:30:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: humanforest.co.jp\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humanforest/security/humanforest-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Electronics
- Prototyping
- Manufacturing
- Software
---
