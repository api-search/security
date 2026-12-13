---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: showmestepbystep.com
  spf: true
hosts:
- cert_expires: Jan 12 14:36:10 2027 GMT
  host: showmestepbystep.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Show Me Step by Step Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Show Me Step by Step, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Show Me Step by Step
provider_slug: showmestepbystep-com
slug: showmestepbystep-com-domain-security
source_filename: showmestepbystep-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: showmestepbystep.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 14:36:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: showmestepbystep.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/showmestepbystep-com/security/showmestepbystep-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Tutorials
- DIY
- Cooking
- Crafts
- Gardening
- Home Improvement
- Adulting
- Tech
---
