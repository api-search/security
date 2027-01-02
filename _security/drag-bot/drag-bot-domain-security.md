---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: dragandbot.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.dragandbot.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Drag Bot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Drag Bot, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Drag Bot
provider_slug: drag-bot
slug: drag-bot-domain-security
source_filename: drag-bot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dragandbot.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: dragandbot.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/drag-bot/security/drag-bot-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Robotics
- Industrial Automation
- ROS
- Manufacturing
- Robot Programming
- No-Code
- Industrial Tech
- KEBA
---
