---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: zoolnasm.com
  spf: true
hosts:
- cert_expires: Jan  1 12:59:59 2027 GMT
  host: www.zoolnasm.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zoolnasm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoolnasm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Zoolnasm
provider_slug: zoolnasm-energy
slug: zoolnasm-energy-domain-security
source_filename: zoolnasm-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zoolnasm.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 12:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: zoolnasm.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoolnasm-energy/security/zoolnasm-energy-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Energy
- Batteries
- Sodium-Ion Batteries
- Energy Storage
- Cathode Materials
- China
---
