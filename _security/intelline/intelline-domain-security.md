---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: intelline.ca
  spf: false
hosts:
- cert_expires: Mar  7 00:05:36 2027 GMT
  host: www.intelline.ca
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Intelline Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Intelline, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Intelline
provider_slug: intelline
slug: intelline-domain-security
source_filename: intelline-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.intelline.ca\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:05:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: intelline.ca\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intelline/security/intelline-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Power Generation
- Fuel‑Agnostic
- Industrial
- Sustainable
---
