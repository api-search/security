---
api_specs:
- filename: qfex-mds-asyncapi.yml
  format: yaml
  label: QFEX Market Data WebSocket (MDS)
  slug: qfex-market-data-websocket-mds
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/qfex/asyncapi/qfex-mds-asyncapi.yml
- filename: qfex-trade-asyncapi.yml
  format: yaml
  label: QFEX Trade WebSocket
  slug: qfex-trade-websocket
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/qfex/asyncapi/qfex-trade-asyncapi.yml
- filename: qfex-market-data-api-openapi.yml
  format: yaml
  label: Qfex Market Data API
  slug: qfex-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qfex/openapi/qfex-market-data-api-openapi.yml
- filename: qfex-pnl-api-openapi.yml
  format: yaml
  label: Qfex Pnl API
  slug: qfex-pnl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qfex/openapi/qfex-pnl-api-openapi.yml
- filename: qfex-user-api-openapi.yml
  format: yaml
  label: Qfex User API
  slug: qfex-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qfex/openapi/qfex-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: qfex.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - openai
hosts:
- cert_expires: Jan 19 07:24:37 2027 GMT
  host: www.qfex.com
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
- cert_expires: Feb 26 10:34:57 2027 GMT
  host: docs.qfex.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: mds.qfex.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Qfex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qfex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Qfex
provider_slug: qfex
slug: qfex-domain-security
source_filename: qfex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qfex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 07:24:37 2027 GMT\n  hsts: false\n- host: docs.qfex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 10:34:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mds.qfex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: qfex.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n\
  \  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qfex/security/qfex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Trading
- Exchange
- Perpetual Futures
- Market Data
- WebSocket
- Foreign Exchange
- Commodities
- Stocks
- Financial Services
- CLI
- Fintech
- Real-Time
---
