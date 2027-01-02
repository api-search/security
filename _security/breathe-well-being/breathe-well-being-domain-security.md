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
  domain: breathewellbeing.in
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.breathewellbeing.in
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Breathe Well-being Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Breathe Well-being, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Breathe Well-being
provider_slug: breathe-well-being
slug: breathe-well-being-domain-security
source_filename: breathe-well-being-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.breathewellbeing.in\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: breathewellbeing.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/breathe-well-being/security/breathe-well-being-domain-security.yml
summary_line: DMARC
tags:
- Company
- Healthcare
- Digital Therapeutics
- Diabetes
- Chronic Care
- Wellness
- Mobile App
- India
---
