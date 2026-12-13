---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: prooflayered.com
  spf: false
hosts:
- cert_expires: Feb  6 04:38:42 2027 GMT
  host: prooflayered.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prooflayered Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prooflayered, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Prooflayered
provider_slug: prooflayered-com
slug: prooflayered-com-domain-security
source_filename: prooflayered-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prooflayered.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 04:38:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: prooflayered.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prooflayered-com/security/prooflayered-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Budgeting
- Excel
- Digital Products
- Denmark
---
