---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: keenon.com
  spf: true
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.keenon.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KEENON Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KEENON Robotics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: KEENON Robotics
provider_slug: keenon-robotics
slug: keenon-robotics-domain-security
source_filename: keenon-robotics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.keenon.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: keenon.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keenon-robotics/security/keenon-robotics-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Frontier Tech
- Robotics
- Service Robots
- Automation
- Delivery Robots
- Hardware
- Embodied AI
---
