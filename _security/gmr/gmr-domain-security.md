---
description: ''
domains:
- bimi: false
  caa:
  - dqcq79cfzkeej.cloudfront.net.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: gmr.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: gmr.xyz
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GMR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GMR, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: GMR
provider_slug: gmr
slug: gmr-domain-security
source_filename: gmr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gmr.xyz\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: gmr.xyz\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - dqcq79cfzkeej.cloudfront.net.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gmr/security/gmr-domain-security.yml
summary_line: DNSSEC
tags:
- Company
- Web3
- Mining
- Research
- Blockchain
---
