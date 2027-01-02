---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: foundryrobotics.ai
  spf: false
hosts:
- cert_expires: Jan 26 06:10:42 2027 GMT
  host: foundryrobotics.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Foundry Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Foundry Robotics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Foundry Robotics
provider_slug: foundry-robotics
slug: foundry-robotics-domain-security
source_filename: foundry-robotics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foundryrobotics.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 06:10:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: foundryrobotics.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foundry-robotics/security/foundry-robotics-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Robotics
- Manufacturing
- Artificial Intelligence
- Autonomous
- Platform
---
