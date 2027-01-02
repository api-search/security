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
  domain: semantha.de
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: www.semantha.de
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Thingsthinking Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thingsthinking, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Thingsthinking
provider_slug: thingsthinking
slug: thingsthinking-domain-security
source_filename: thingsthinking-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.semantha.de\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: semantha.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thingsthinking/security/thingsthinking-domain-security.yml
summary_line: DMARC
tags:
- Company
- Semantic AI
- Natural Language Processing
- Document Analysis
- Enterprise Search
- Contract Analysis
- Text Analytics
- Machine Learning
- Compliance
- REST API
- Germany
---
