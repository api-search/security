---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: universal-robots.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: www.universal-robots.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 12:59:48 2027 GMT
  host: docs.universal-robots.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Universal Robots Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Universal Robots, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Universal Robots
provider_slug: universal-robots
slug: universal-robots-domain-security
source_filename: universal-robots-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.universal-robots.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.universal-robots.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:59:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: universal-robots.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/universal-robots/security/universal-robots-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Robotics
- Collaborative Robots
- Cobots
- Industrial Automation
- Manufacturing
- Poly Scope
- PolyScopeX
- URCaps
- URScript
- RTDE
- ROS
- ROS 2
- Teradyne
- Danish
- Hardware
---
