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
  domain: nasn-auto.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: nasn-auto.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: nasn-auto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for nasn-auto, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: nasn-auto
provider_slug: nasn-auto
slug: nasn-auto-domain-security
source_filename: nasn-auto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nasn-auto.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: nasn-auto.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nasn-auto/security/nasn-auto-domain-security.yml
summary_line: DMARC
tags:
- Company
- Automotive
- Automotive Electronics
- Brake-by-Wire
- Steer-by-Wire
- Autonomous Driving
- Hardware
- Manufacturing
- China
---
