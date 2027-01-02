---
api_specs:
- filename: degenhedge-com-fees-api-openapi.yml
  format: yaml
  label: DegenHedge Fees API
  slug: degenhedge-com-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/degenhedge-com/openapi/degenhedge-com-fees-api-openapi.yml
- filename: degenhedge-com-market-data-api-openapi.yml
  format: yaml
  label: DegenHedge market data API
  slug: degenhedge-com-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/degenhedge-com/openapi/degenhedge-com-market-data-api-openapi.yml
- filename: degenhedge-com-record-api-openapi.yml
  format: yaml
  label: DegenHedge Record API
  slug: degenhedge-com-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/degenhedge-com/openapi/degenhedge-com-record-api-openapi.yml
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
  domain: degenhedge.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 12:51:19 2027 GMT
  host: degenhedge.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DegenHedge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DegenHedge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DegenHedge
provider_slug: degenhedge-com
slug: degenhedge-com-domain-security
source_filename: degenhedge-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: degenhedge.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 12:51:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: degenhedge.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/degenhedge-com/security/degenhedge-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Prediction Markets
- Kalshi
- Bitcoin
- Trading Signals
- Telegram
- Sports Betting
- MCP
- Market Data
---
