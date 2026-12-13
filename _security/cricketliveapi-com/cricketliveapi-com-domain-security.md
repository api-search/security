---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: cricketliveapi.com
  spf: false
hosts:
- cert_expires: Jan 22 15:32:22 2027 GMT
  host: cricketliveapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cricket API for Live Scores and Fantasy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cricket API for Live Scores and Fantasy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Cricket API for Live Scores and Fantasy
provider_slug: cricketliveapi-com
slug: cricketliveapi-com-domain-security
source_filename: cricketliveapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cricketliveapi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 15:32:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cricketliveapi.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cricketliveapi-com/security/cricketliveapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cricket
- Live Scores
- Fantasy
- Sports Data
- Developer Tools
---
