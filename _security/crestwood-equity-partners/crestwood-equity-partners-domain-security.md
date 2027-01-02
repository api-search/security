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
  domain: crestwoodlp.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - docusign
  - dropbox
  - google
  - microsoft
hosts:
- host: www.crestwoodlp.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Crestwood Equity Partners Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crestwood Equity Partners, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Crestwood Equity Partners
provider_slug: crestwood-equity-partners
slug: crestwood-equity-partners-domain-security
source_filename: crestwood-equity-partners-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.crestwoodlp.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: crestwoodlp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crestwood-equity-partners/security/crestwood-equity-partners-domain-security.yml
summary_line: DMARC
tags:
- Acquired
- Crude Oil
- Energy
- Energy Transfer
- Gathering
- Midstream
- Natural Gas
- NGL
- Pipelines
- Processing
- Storage
- Transportation
---
