---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: lemonphotonics.com
  spf: true
hosts:
- cert_expires: Jan 28 06:31:36 2027 GMT
  host: www.lemonphotonics.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lemonphotonics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lemonphotonics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Lemonphotonics
provider_slug: lemonphotonics
slug: lemonphotonics-domain-security
source_filename: lemonphotonics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lemonphotonics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 06:31:36 2027 GMT\n  hsts: null\ndomains:\n- domain: lemonphotonics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lemonphotonics/security/lemonphotonics-domain-security.yml
summary_line: TLSv1.3
tags:
- VCSEL
- HCSEL
- EEL
- Photonics
---
