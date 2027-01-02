---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: monda.com
  spf: true
hosts:
- cert_expires: Jan 27 14:26:46 2027 GMT
  host: monda.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Monda Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Monda, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Monda
provider_slug: monda
slug: monda-domain-security
source_filename: monda-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: monda.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:26:46 2027 GMT\n  hsts: false\ndomains:\n- domain: monda.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monda/security/monda-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Welding
- Safety
- Industrial
- Equipment
- Manufacturing
---
