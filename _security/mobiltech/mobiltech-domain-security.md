---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: mobiltech.io
  spf: true
hosts:
- cert_expires: Feb  7 03:48:01 2027 GMT
  host: www.mobiltech.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mobiltech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mobiltech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Mobiltech
provider_slug: mobiltech
slug: mobiltech-domain-security
source_filename: mobiltech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mobiltech.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 03:48:01 2027 GMT\n  hsts: false\ndomains:\n- domain: mobiltech.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mobiltech/security/mobiltech-domain-security.yml
summary_line: TLSv1.3
tags:
- Digital Twin
- LiDAR
- Sensor Fusion
- Autonomous Driving
- Smart City
- Simulation
- Mapping
---
