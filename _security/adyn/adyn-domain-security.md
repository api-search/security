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
  domain: adyn.com
  spf: true
hosts:
- cert_expires: Jan 11 05:10:48 2027 GMT
  host: adyn.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Adyn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adyn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Adyn
provider_slug: adyn
slug: adyn-domain-security
source_filename: adyn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adyn.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 05:10:48 2027 GMT\n  hsts: false\ndomains:\n- domain: adyn.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adyn/security/adyn-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Birth Control
- hormone analysis
- Personalized Medicine
---
