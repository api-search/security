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
  domain: nimblerobotics.com
  spf: true
hosts:
- cert_expires: Feb 18 06:26:51 2027 GMT
  host: www.nimblerobotics.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nimble Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nimble Robotics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nimble Robotics
provider_slug: nimbleai
slug: nimbleai-domain-security
source_filename: nimbleai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nimblerobotics.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 18 06:26:51 2027 GMT\n  hsts: null\ndomains:\n- domain: nimblerobotics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nimbleai/security/nimbleai-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Medical Devices
- Rehabilitation
- Robotics
- Exoskeleton
- Italy
---
