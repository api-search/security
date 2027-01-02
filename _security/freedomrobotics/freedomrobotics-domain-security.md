---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: freedomrobotics.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: www.freedomrobotics.com
  https: false
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Freedom Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freedom Robotics, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Freedom Robotics
provider_slug: freedomrobotics
slug: freedomrobotics-domain-security
source_filename: freedomrobotics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.freedomrobotics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: false\ndomains:\n- domain: freedomrobotics.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freedomrobotics/security/freedomrobotics-domain-security.yml
summary_line: DNSSEC
tags:
- Robotics
- Robot Fleet Management
- Fleet Operations
- Robotics Infrastructure
- Remote Teleoperation
- Robotics Observability
- ROS
- ROS 2
- Device Management
- Deployment Management
- Cobots
- AMR
- Drones
- Industrial Robots
- Embodied AI
---
