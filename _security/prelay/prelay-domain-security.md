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
  dnssec: true
  dnssec_validated: true
  domain: prelay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - hubspot
  - microsoft
  - zoom
hosts:
- host: www.prelay.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prelay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prelay, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Prelay
provider_slug: prelay
slug: prelay-domain-security
source_filename: prelay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.prelay.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: prelay.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prelay/security/prelay-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- Sales
- Revenue Operations
- Deal Collaboration
- Team Selling
- Software-as-a-Service
- Defunct
---
