---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: rewindmap.com
  spf: true
hosts:
- cert_expires: Jan 29 02:06:41 2027 GMT
  host: rewindmap.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RewindMap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RewindMap, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: RewindMap
provider_slug: rewindmap-com
slug: rewindmap-com-domain-security
source_filename: rewindmap-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rewindmap.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 02:06:41 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: rewindmap.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rewindmap-com/security/rewindmap-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- History
- Education
- Open Data
- Cartography
- Interactive
---
