---
api_specs:
- filename: oddpool-feeds-asyncapi.yml
  format: yaml
  label: Oddpool WebSocket Feeds
  slug: oddpool-websocket-feeds
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/oddpool/asyncapi/oddpool-feeds-asyncapi.yml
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
  domain: oddpool.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 02:29:57 2027 GMT
  host: www.oddpool.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 05:46:20 2027 GMT
  host: docs.oddpool.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 12:41:52 2027 GMT
  host: api.oddpool.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Oddpool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oddpool, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Oddpool
provider_slug: oddpool
slug: oddpool-domain-security
source_filename: oddpool-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.oddpool.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 02:29:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.oddpool.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 05:46:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.oddpool.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 12:41:52 2027 GMT\n  hsts: null\ndomains:\n- domain: oddpool.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oddpool/security/oddpool-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Prediction Markets
- Market Data
- Financial Data
- Trading
- Fintech
- Data Aggregation
- WebSocket
- Historical Data
- Kalshi
- Polymarket
- Real-Time
---
