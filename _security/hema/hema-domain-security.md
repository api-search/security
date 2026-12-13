---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: hema.nl
  spf: true
hosts:
- cert_expires: Feb 18 14:58:53 2027 GMT
  host: hema.nl
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HEMA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HEMA, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: HEMA
provider_slug: hema
slug: hema-domain-security
source_filename: hema-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hema.nl\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 18 14:58:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hema.nl\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hema/security/hema-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Company
- Retail
- E-Commerce
- Consumer Goods
- Netherlands
- Security
---
