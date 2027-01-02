---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paycrunch.in
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- host: paycrunch.in
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PayCrunch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayCrunch, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PayCrunch
provider_slug: paycrunch
slug: paycrunch-domain-security
source_filename: paycrunch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paycrunch.in\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: paycrunch.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paycrunch/security/paycrunch-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Payments
- Credit
- Fintech
- UPI
- Students
- India
---
