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
  domain: elementus.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- host: www.elementus.io
  https: false
  https_record:
    present: false
- host: attribution-api.elementus.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Elementus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elementus, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Elementus
provider_slug: elementus
slug: elementus-domain-security
source_filename: elementus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elementus.io\n  https_record:\n    present: false\n  https: false\n- host: attribution-api.elementus.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: elementus.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elementus/security/elementus-domain-security.yml
summary_line: DMARC
tags:
- Company
- Blockchain
- Cryptocurrency
- Analytics
- Compliance
- Financial Crime
- Sanctions Screening
- Data
- Web3
---
