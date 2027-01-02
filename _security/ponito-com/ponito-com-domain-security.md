---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ponito.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: ponito.com
  https: false
  https_record:
    present: false
- host: www.ponito.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ponito Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ponito, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ponito
provider_slug: ponito-com
slug: ponito-com-domain-security
source_filename: ponito-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ponito.com\n  https_record:\n    present: false\n  https: false\n- host: www.ponito.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ponito.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ponito-com/security/ponito-com-domain-security.yml
summary_line: DMARC
tags:
- Price Comparison
- E-Commerce
- Consumer Tools
- Swiss Market
- Product Reviews
---
