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
  domain: mightybuildings.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - miro
hosts:
- host: www.mightybuildings.com
  https: false
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mighty Buildings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mighty Buildings, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mighty Buildings
provider_slug: mighty-buildings
slug: mighty-buildings-domain-security
source_filename: mighty-buildings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mightybuildings.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: false\ndomains:\n- domain: mightybuildings.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mighty-buildings/security/mighty-buildings-domain-security.yml
summary_line: DMARC
tags:
- Company
- Construction
- Construction Technology
- 3D Printing
- Advanced Manufacturing
- Prefabrication
- Modular Housing
- Housing
- Real Estate
- Building Materials
- Robotics
- Sustainability
- Acquired
---
