---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: midiagnostics.com
  spf: true
hosts:
- cert_expires: Mar 13 11:04:29 2027 GMT
  host: midiagnostics.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Midiagnostics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Midiagnostics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Midiagnostics
provider_slug: midiagnostics
slug: midiagnostics-domain-security
source_filename: midiagnostics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: midiagnostics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 11:04:29 2027 GMT\n  hsts: false\ndomains:\n- domain: midiagnostics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/midiagnostics/security/midiagnostics-domain-security.yml
summary_line: TLSv1.3
tags:
- Diagnostics
- Molecular Diagnostics
- Healthcare
- Point of Care
- Silicon Chip
- PCR
---
