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
  dnssec: false
  dnssec_validated: false
  domain: diligentrobots.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Feb  7 11:39:46 2027 GMT
  host: www.diligentrobots.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Diligent Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Diligent Robotics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Diligent Robotics
provider_slug: diligent-robotics
slug: diligent-robotics-domain-security
source_filename: diligent-robotics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.diligentrobots.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 11:39:46 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: diligentrobots.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/diligent-robotics/security/diligent-robotics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Robotics
- Healthcare Robotics
- Hospital Automation
- Service Robots
- Mobile Manipulation
- Social Robots
- Autonomous Delivery
- Moxi
- Embodied AI
- Human-Robot Interaction
- Healthcare
- Hospitals
- Nursing
- Hardware
---
