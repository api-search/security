---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents:
    - alpn:
      - h2
      - h3
      target: simlab.measmony.me
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: simlab.measmony.me
    published: true
  dnssec: true
  dnssec_validated: true
  domain: measmony.me
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 11 12:51:11 2027 GMT
  host: alpha.measmony.me
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 12:51:11 2027 GMT
  host: simlab.measmony.me
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Alpha Sim Lab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alpha Sim Lab, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Alpha Sim Lab
provider_slug: measmony-me
slug: measmony-me-domain-security
source_filename: measmony-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alpha.measmony.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:51:11 2027 GMT\n  hsts: false\n- host: simlab.measmony.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:51:11 2027 GMT\n  hsts: null\ndomains:\n- domain: measmony.me\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: simlab.measmony.me\n      alpn:\n      -\
  \ h2\n      - h3\n    agents:\n    - target: simlab.measmony.me\n      alpn:\n      - h2\n      - h3\n"
source_yaml_url: https://artifacts.apis.io/measmony-me/security/measmony-me-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Trading
- Risk Management
- Fintech
- Pre-Trade
---
