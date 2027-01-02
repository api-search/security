---
api_specs:
- filename: cryptocompare-asyncapi.yml
  format: yaml
  label: CryptoCompare Streaming WebSocket
  slug: streamer
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/cryptocompare/asyncapi/cryptocompare-asyncapi.yml
- filename: cryptocompare-asset-api-openapi.yml
  format: yaml
  label: CryptoCompare Asset API
  slug: cryptocompare-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-asset-api-openapi.yml
- filename: cryptocompare-blockchain-api-openapi.yml
  format: yaml
  label: CryptoCompare Blockchain API
  slug: cryptocompare-blockchain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-blockchain-api-openapi.yml
- filename: cryptocompare-coins-api-openapi.yml
  format: yaml
  label: CryptoCompare Coins API
  slug: cryptocompare-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-coins-api-openapi.yml
- filename: cryptocompare-exchanges-api-openapi.yml
  format: yaml
  label: CryptoCompare Exchanges API
  slug: cryptocompare-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-exchanges-api-openapi.yml
- filename: cryptocompare-futures-api-openapi.yml
  format: yaml
  label: CryptoCompare Futures API
  slug: cryptocompare-futures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-futures-api-openapi.yml
- filename: cryptocompare-historical-api-openapi.yml
  format: yaml
  label: CryptoCompare Historical API
  slug: cryptocompare-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-historical-api-openapi.yml
- filename: cryptocompare-index-api-openapi.yml
  format: yaml
  label: CryptoCompare Index API
  slug: cryptocompare-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-index-api-openapi.yml
- filename: cryptocompare-on-chain-api-openapi.yml
  format: yaml
  label: CryptoCompare On-Chain API
  slug: cryptocompare-on-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-on-chain-api-openapi.yml
- filename: cryptocompare-options-api-openapi.yml
  format: yaml
  label: CryptoCompare Options API
  slug: cryptocompare-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-options-api-openapi.yml
- filename: cryptocompare-overview-api-openapi.yml
  format: yaml
  label: CryptoCompare Overview API
  slug: cryptocompare-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-overview-api-openapi.yml
- filename: cryptocompare-price-api-openapi.yml
  format: yaml
  label: CryptoCompare Price API
  slug: cryptocompare-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-price-api-openapi.yml
- filename: cryptocompare-social-api-openapi.yml
  format: yaml
  label: CryptoCompare Social API
  slug: cryptocompare-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-social-api-openapi.yml
- filename: cryptocompare-spot-api-openapi.yml
  format: yaml
  label: CryptoCompare Spot API
  slug: cryptocompare-spot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-spot-api-openapi.yml
- filename: cryptocompare-top-lists-api-openapi.yml
  format: yaml
  label: CryptoCompare Top Lists API
  slug: cryptocompare-top-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-top-lists-api-openapi.yml
- filename: cryptocompare-news-api-openapi.yml
  format: yaml
  label: CryptoCompare News API
  slug: cryptocompare-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-news-api-openapi.yml
- filename: cryptocompare-orderbook-api-openapi.yml
  format: yaml
  label: CryptoCompare Orderbook API
  slug: cryptocompare-orderbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocompare/openapi/cryptocompare-orderbook-api-openapi.yml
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
  domain: coindesk.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - postman
  - slack
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cryptocompare.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  2 15:19:40 2027 GMT
  host: data.coindesk.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 13:42:51 2027 GMT
  host: developers.coindesk.com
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
- cert_expires: Jan 24 10:07:28 2027 GMT
  host: streamer.cryptocompare.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CryptoCompare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CryptoCompare, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CryptoCompare
provider_slug: cryptocompare
slug: cryptocompare-domain-security
source_filename: cryptocompare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: data.coindesk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:19:40 2027 GMT\n  hsts: false\n- host: developers.coindesk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 13:42:51 2027 GMT\n  hsts: false\n- host: streamer.cryptocompare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 10:07:28 2027 GMT\n  hsts: false\ndomains:\n- domain: coindesk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n\
  \  - openai\n  - postman\n  - slack\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cryptocompare.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cryptocompare/security/cryptocompare-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Cryptocurrency
- Market Data
- Reference Rates
- News
- Blockchain
- Onchain
- Order Book
- Streaming
- Index
- Real-Time
---
