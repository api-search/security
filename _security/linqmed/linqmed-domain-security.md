---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: linqmed.net
  spf: true
hosts:
- cert_expires: Jan 29 21:25:27 2027 GMT
  host: linqmed.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Linqmed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Linqmed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Linqmed
provider_slug: linqmed
slug: linqmed-domain-security
source_filename: linqmed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: linqmed.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:25:27 2027 GMT\n  hsts: false\ndomains:\n- domain: linqmed.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linqmed/security/linqmed-domain-security.yml
summary_line: TLSv1.3
tags:
- Biotechnology
- Oncology
- Radiopharmaceuticals
- Japan
- Healthcare
---
