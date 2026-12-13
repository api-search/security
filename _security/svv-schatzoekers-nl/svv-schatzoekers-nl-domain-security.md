---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: svv-schatzoekers.nl
  spf: true
hosts:
- cert_expires: Jan  3 23:22:33 2027 GMT
  host: svv-schatzoekers.nl
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SVV-Schatzoekers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SVV-Schatzoekers, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SVV-Schatzoekers
provider_slug: svv-schatzoekers-nl
slug: svv-schatzoekers-nl-domain-security
source_filename: svv-schatzoekers-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: svv-schatzoekers.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 23:22:33 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: svv-schatzoekers.nl\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/svv-schatzoekers-nl/security/svv-schatzoekers-nl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Retail
- E-Commerce
- Anime
- Collectibles
- Netherlands
---
