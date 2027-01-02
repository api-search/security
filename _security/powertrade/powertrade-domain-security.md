---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: power.trade
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- host: power.trade
  https: false
  https_record:
    present: false
- host: api.rest.prod.power.trade
  https: false
  https_record:
    present: false
- host: api.wss.prod.power.trade
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PowerTrade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PowerTrade, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PowerTrade
provider_slug: powertrade
slug: powertrade-domain-security
source_filename: powertrade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: power.trade\n  https_record:\n    present: false\n  https: false\n- host: api.rest.prod.power.trade\n  https_record:\n    present: false\n  https: false\n- host: api.wss.prod.power.trade\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: power.trade\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/powertrade/security/powertrade-domain-security.yml
summary_line: DMARC
tags:
- Company
- Cryptocurrency
- Derivatives
- Options
- Perpetual Futures
- Trading
- Exchange
- Financial Services
- WebSocket
- FIX
- Market Data
---
