---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: makerverse.com
  spf: true
hosts:
- cert_expires: Feb 21 06:18:50 2027 GMT
  host: www.makerverse.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Makerverse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Makerverse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Makerverse
provider_slug: makerverse
slug: makerverse-domain-security
source_filename: makerverse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.makerverse.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 21 06:18:50 2027 GMT\n  hsts: false\ndomains:\n- domain: makerverse.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/makerverse/security/makerverse-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Manufacturing
- CNC Machining
- 3D Printing
- Sheet Metal Fabrication
- Injection Molding
- Industrial Parts
- Supply Chain
- Engineering Services
---
