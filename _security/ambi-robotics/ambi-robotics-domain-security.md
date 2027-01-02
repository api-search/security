---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ambirobotics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 15 04:03:55 2027 GMT
  host: www.ambirobotics.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ambi Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ambi Robotics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Ambi Robotics
provider_slug: ambi-robotics
slug: ambi-robotics-domain-security
source_filename: ambi-robotics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ambirobotics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:03:55 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: ambirobotics.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ambi-robotics/security/ambi-robotics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Robotics
- AI Robotics
- Embodied AI
- Parcel Sortation
- Parcel Induction
- Logistics
- Last Mile Delivery
- Middle Mile
- Reverse Logistics
- Warehouse Automation
- E-Commerce Fulfillment
- Postal Automation
- Foundation Models
- Sim2 Real
- Computer Vision
- Fleet Management
- AmbiOS
- Ambi Sort
- Ambi Stack
- Ambi Vision
- PRIME-1
- Pitney Bowes
- Berkeley
- Hardware
---
