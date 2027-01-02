---
api_specs:
- filename: tradestation-streaming-asyncapi.yml
  format: yaml
  label: TradeStation Streaming API
  slug: tradestation-streaming
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/tradestation/asyncapi/tradestation-streaming-asyncapi.yml
- filename: tradestation-accounts-api-openapi.yml
  format: yaml
  label: TradeStation Accounts API
  slug: tradestation-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-accounts-api-openapi.yml
- filename: tradestation-market-data-api-openapi.yml
  format: yaml
  label: TradeStation Market Data API
  slug: tradestation-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-market-data-api-openapi.yml
- filename: tradestation-options-api-openapi.yml
  format: yaml
  label: TradeStation Options API
  slug: tradestation-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-options-api-openapi.yml
- filename: tradestation-order-execution-api-openapi.yml
  format: yaml
  label: TradeStation Order Execution API
  slug: tradestation-order-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-order-execution-api-openapi.yml
- filename: tradestation-reference-data-api-openapi.yml
  format: yaml
  label: TradeStation Reference Data API
  slug: tradestation-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-reference-data-api-openapi.yml
- filename: tradestation-brokerage-api-openapi.yml
  format: yaml
  label: TradeStation Brokerage API
  slug: tradestation-brokerage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-brokerage-api-openapi.yml
- filename: tradestation-marketdata-api-openapi.yml
  format: yaml
  label: TradeStation Marketdata API
  slug: tradestation-marketdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-marketdata-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tradestation.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - miro
  - stripe
  - twilio
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: www.tradestation.com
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
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: api.tradestation.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: sim-api.tradestation.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TradeStation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TradeStation, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TradeStation
provider_slug: tradestation
slug: tradestation-domain-security
source_filename: tradestation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tradestation.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: null\n- host: api.tradestation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: null\n- host: sim-api.tradestation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tradestation.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - miro\n  - stripe\n  - twilio\n  mx:\
  \ 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradestation/security/tradestation-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Brokerage
- Cryptocurrency
- Finance
- Futures
- Market Data
- Options
- Stocks
- Trading
- Financial Services
---
