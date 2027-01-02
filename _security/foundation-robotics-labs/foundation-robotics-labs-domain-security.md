---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: foundation.bot
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 16 09:13:44 2027 GMT
  host: foundation.bot
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Foundation Robotics Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Foundation Robotics Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Foundation Robotics Labs
provider_slug: foundation-robotics-labs
slug: foundation-robotics-labs-domain-security
source_filename: foundation-robotics-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foundation.bot\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 09:13:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: foundation.bot\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foundation-robotics-labs/security/foundation-robotics-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Robotics
- Humanoid Robots
- Embodied AI
- Foundation Models
- Defense
- Industrial Automation
- Logistics
- Hardware
- Phantom
- Cortex
- Autonomous Systems
- San Francisco
---
