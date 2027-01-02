---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: musicandrobots.com
  spf: true
hosts:
- cert_expires: Mar 11 19:17:01 2027 GMT
  host: musicandrobots.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Music and Robots Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Music and Robots, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Music and Robots
provider_slug: music-and-robots
slug: music-and-robots-domain-security
source_filename: music-and-robots-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: musicandrobots.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 19:17:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: musicandrobots.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/music-and-robots/security/music-and-robots-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Entertainment
- Music
- Artificial Intelligence
- Sync
---
