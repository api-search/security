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
  domain: 6cloudtech.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- host: www.6cloudtech.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 6Cloud Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 6Cloud Technology, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 6Cloud Technology
provider_slug: 6cloudtechnology
slug: 6cloudtechnology-domain-security
source_filename: 6cloudtechnology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.6cloudtech.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: 6cloudtech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/6cloudtechnology/security/6cloudtechnology-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Security
- Cybersecurity
- Industrial Control Systems
- Operational Technology
- Critical Infrastructure
- Network Security
- Cloud Security
- Artificial Intelligence
- Firewall
- Intrusion Detection
- China
---
