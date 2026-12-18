---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: giga-storage.com
  spf: true
hosts:
- cert_expires: Mar  2 05:11:52 2027 GMT
  host: giga-storage.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GIGA Storage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GIGA Storage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GIGA Storage
provider_slug: giga-storage
slug: giga-storage-domain-security
source_filename: giga-storage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: giga-storage.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 05:11:52 2027 GMT\n  hsts: false\ndomains:\n- domain: giga-storage.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/giga-storage/security/giga-storage-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Energy Storage
- Battery Storage
- Renewable
- Sustainability
- Grid
- Netherlands
- Europe
---
