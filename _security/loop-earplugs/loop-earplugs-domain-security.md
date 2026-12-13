---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: loop-earplugs.com
  spf: true
hosts:
- cert_expires: Feb 24 22:35:21 2027 GMT
  host: loop-earplugs.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Loop Earplugs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loop Earplugs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Loop Earplugs
provider_slug: loop-earplugs
slug: loop-earplugs-domain-security
source_filename: loop-earplugs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loop-earplugs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 22:35:21 2027 GMT\n  hsts: false\ndomains:\n- domain: loop-earplugs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loop-earplugs/security/loop-earplugs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Audio
- Health
- Consumer Goods
- E-Commerce
---
