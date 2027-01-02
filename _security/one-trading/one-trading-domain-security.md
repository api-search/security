---
api_specs:
- filename: one-trading-streams-asyncapi.yml
  format: yaml
  label: One Trading WebSocket Streams API
  slug: one-trading-websocket-streams-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/one-trading/asyncapi/one-trading-streams-asyncapi.yml
- filename: one-trading-funding-api-openapi.yml
  format: yaml
  label: One Trading Funding API
  slug: one-trading-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-trading/openapi/one-trading-funding-api-openapi.yml
- filename: one-trading-futures-api-openapi.yml
  format: yaml
  label: One Trading Futures API
  slug: one-trading-futures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-trading/openapi/one-trading-futures-api-openapi.yml
- filename: one-trading-public-api-openapi.yml
  format: yaml
  label: One Trading Public API
  slug: one-trading-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-trading/openapi/one-trading-public-api-openapi.yml
- filename: one-trading-trading-api-openapi.yml
  format: yaml
  label: One Trading API
  slug: one-trading-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-trading/openapi/one-trading-trading-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onetrading.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - miro
  - openai
  - slack
hosts:
- cert_expires: Mar 11 14:09:07 2027 GMT
  host: onetrading.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 10:59:58 2027 GMT
  host: docs.onetrading.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 23 01:59:16 2027 GMT
  host: streams.fast.onetrading.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: One Trading Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for One Trading, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: One Trading
provider_slug: one-trading
slug: one-trading-domain-security
source_filename: one-trading-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onetrading.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 14:09:07 2027 GMT\n  hsts: false\n- host: docs.onetrading.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 10:59:58 2027 GMT\n  hsts: false\n- host: streams.fast.onetrading.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 01:59:16 2027 GMT\n  hsts: null\ndomains:\n- domain: onetrading.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/one-trading/security/one-trading-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cryptocurrency
- Cryptocurrency Exchange
- Trading
- Derivatives
- Futures
- Financial Services
- Market Data
- WebSocket
- Fintech
- Real-Time
---
