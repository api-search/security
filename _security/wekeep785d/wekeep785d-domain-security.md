---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2027-01-01'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wekeep.co.kr
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: wekeep.co.kr
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wekeep785d Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wekeep785d, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Wekeep785d
provider_slug: wekeep785d
slug: wekeep785d-domain-security
source_filename: wekeep785d-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2027-01-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wekeep.co.kr\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: wekeep.co.kr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2027-01-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wekeep785d/security/wekeep785d-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
