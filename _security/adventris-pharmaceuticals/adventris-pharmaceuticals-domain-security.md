---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: adventris.com
  spf: true
hosts:
- cert_expires: Jan 16 23:14:05 2027 GMT
  host: adventris.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Adventris Pharmaceuticals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adventris Pharmaceuticals, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Adventris Pharmaceuticals
provider_slug: adventris-pharmaceuticals
slug: adventris-pharmaceuticals-domain-security
source_filename: adventris-pharmaceuticals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adventris.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 23:14:05 2027 GMT\n  hsts: null\ndomains:\n- domain: adventris.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adventris-pharmaceuticals/security/adventris-pharmaceuticals-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Biotechnology
- Oncology
- Immunotherapy
- Cancer
---
