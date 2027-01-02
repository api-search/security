---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: instapainting.com
  spf: true
hosts:
- cert_expires: Mar 16 00:49:32 2027 GMT
  host: instapainting.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Instapainting Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Instapainting, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Instapainting
provider_slug: instapainting
slug: instapainting-domain-security
source_filename: instapainting-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: instapainting.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 00:49:32 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: instapainting.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instapainting/security/instapainting-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Art
- E-Commerce
- Custom
- Photography
---
