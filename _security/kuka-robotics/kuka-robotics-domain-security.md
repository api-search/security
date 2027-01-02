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
  domain: kuka.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 10 10:43:34 2027 GMT
  host: www.kuka.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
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
name: KUKA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KUKA, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: KUKA
provider_slug: kuka-robotics
slug: kuka-robotics-domain-security
source_filename: kuka-robotics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kuka.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:43:34 2027 GMT\n  hsts: null\ndomains:\n- domain: kuka.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kuka-robotics/security/kuka-robotics-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Robotics
- Industrial Robots
- Industrial Automation
- Collaborative Robots
- Cobots
- Autonomous Mobile Robots
- Robot Controllers
- Robot Operating System
- KRL
- KSS
- KR C4
- KR C5
- iiQKA
- LBR iiwa
- PROFINET
- OPC UA
- Manufacturing
- Automotive
- Intralogistics
- Welding
- Palletizing
- Hardware
- Germany
- Midea
---
