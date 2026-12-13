---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: 1849.bio
  spf: true
hosts:
- cert_expires: Feb 28 01:55:03 2027 GMT
  host: www.1849.bio
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 1849 bio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 1849 bio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: 1849 bio
provider_slug: 1849-bio
slug: 1849-bio-domain-security
source_filename: 1849-bio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.1849.bio\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 01:55:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: 1849.bio\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/1849-bio/security/1849-bio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Biotechnology
- Mining
- High Throughput
- Screening
- Copper
---
