---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: tensor.auto
  spf: true
hosts:
- cert_expires: Feb 26 19:08:50 2027 GMT
  host: tensor.auto
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tensor Auto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tensor Auto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tensor Auto
provider_slug: tensor-auto
slug: tensor-auto-domain-security
source_filename: tensor-auto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tensor.auto\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 19:08:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tensor.auto\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tensor-auto/security/tensor-auto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Autonomous Vehicles
- Robocar
- Personal Transportation
- Sensors
- Supercomputer
- Level 4 Autonomy
---
