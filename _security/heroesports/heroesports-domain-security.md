---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: heroesports.com
  spf: true
hosts:
- cert_expires: Apr 25 10:01:52 2027 GMT
  host: heroesports.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hero Esports Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hero Esports, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Hero Esports
provider_slug: heroesports
slug: heroesports-domain-security
source_filename: heroesports-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heroesports.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 10:01:52 2027 GMT\n  hsts: false\ndomains:\n- domain: heroesports.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heroesports/security/heroesports-domain-security.yml
summary_line: TLSv1.3
tags:
- Esports
- Gaming
- Asia
- Live Broadcast
- Tournament
---
