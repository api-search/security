---
api_specs:
- filename: crypto-com-account-balance-and-positions-api-openapi.yml
  format: yaml
  label: Crypto.com Account Balance and Positions API
  slug: crypto-com-account-balance-and-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crypto-com/openapi/crypto-com-account-balance-and-positions-api-openapi.yml
- filename: crypto-com-advanced-order-management-api-openapi.yml
  format: yaml
  label: Crypto.com Advanced Order Management API
  slug: crypto-com-advanced-order-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crypto-com/openapi/crypto-com-advanced-order-management-api-openapi.yml
- filename: crypto-com-crypto-wallet-api-openapi.yml
  format: yaml
  label: Crypto.com Crypto Wallet API
  slug: crypto-com-crypto-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crypto-com/openapi/crypto-com-crypto-wallet-api-openapi.yml
- filename: crypto-com-fiat-wallet-api-openapi.yml
  format: yaml
  label: Crypto.com Fiat Wallet API
  slug: crypto-com-fiat-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crypto-com/openapi/crypto-com-fiat-wallet-api-openapi.yml
- filename: crypto-com-otc-rfq-for-taker-api-openapi.yml
  format: yaml
  label: Crypto.com OTC RFQ for Taker API
  slug: crypto-com-otc-rfq-for-taker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crypto-com/openapi/crypto-com-otc-rfq-for-taker-api-openapi.yml
- filename: crypto-com-reference-and-market-data-api-openapi.yml
  format: yaml
  label: Crypto.com Reference and Market Data API
  slug: crypto-com-reference-and-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crypto-com/openapi/crypto-com-reference-and-market-data-api-openapi.yml
- filename: crypto-com-staking-api-openapi.yml
  format: yaml
  label: Crypto.com Staking API
  slug: crypto-com-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crypto-com/openapi/crypto-com-staking-api-openapi.yml
- filename: crypto-com-trading-api-openapi.yml
  format: yaml
  label: Crypto.com Trading API
  slug: crypto-com-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crypto-com/openapi/crypto-com-trading-api-openapi.yml
- filename: crypto-com-trading-bot-api-api-openapi.yml
  format: yaml
  label: Crypto.com Trading Bot API
  slug: crypto-com-trading-bot-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crypto-com/openapi/crypto-com-trading-bot-api-api-openapi.yml
- filename: crypto-com-transaction-history-api-openapi.yml
  format: yaml
  label: Crypto.com Transaction History API
  slug: crypto-com-transaction-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crypto-com/openapi/crypto-com-transaction-history-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: crypto.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Feb 21 16:04:54 2027 GMT
  host: crypto.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 27 07:55:54 2027 GMT
  host: exchange-developer.crypto.com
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
- cert_expires: Feb 27 07:55:54 2027 GMT
  host: stream.crypto.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Crypto.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crypto.com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Crypto.com
provider_slug: crypto-com
slug: crypto-com-domain-security
source_filename: crypto-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crypto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:04:54 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: exchange-developer.crypto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 07:55:54 2027 GMT\n  hsts: false\n- host: stream.crypto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 07:55:54 2027 GMT\n  hsts: null\ndomains:\n- domain: crypto.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n\
  \  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - slack\n  - stripe\n  - twilio\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crypto-com/security/crypto-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Cryptocurrency Exchange
- Trading
- Derivatives
- Market Data
- Digital Assets
- Payments
- Merchant Payments
- Blockchain
- cronos
- DeFi
- Staking
- Fintech
- MCP
- Agent-Native
---
