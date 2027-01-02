---
api_specs:
- filename: docs
  format: yaml
  label: xRocket Exchange API
  slug: xrocket-exchange-api
  spec_type: OpenAPI
  url: https://exchange.api.xrocket.exchange/api/docs
- filename: openapi.yaml
  format: yaml
  label: xRocket Pay API
  slug: xrocket-pay-api
  spec_type: OpenAPI
  url: https://pay.api.xrocket.exchange/api/docs/
description: ''
domains:
- bimi: false
  caa:
  - xrocket.exchange.cdn.cloudflare.net.
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: xrocket.exchange
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 10:23:45 2027 GMT
  host: xrocket.exchange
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
- cert_expires: Feb  3 03:40:41 2027 GMT
  host: docs.xrocket.exchange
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
- cert_expires: Feb  2 22:45:16 2027 GMT
  host: pay.api.xrocket.exchange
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
name: xRocket Exchange API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xRocket Exchange API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: xRocket Exchange API
provider_slug: xrocket-pay-api
slug: xrocket-pay-api-domain-security
source_filename: xrocket-pay-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xrocket.exchange\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 10:23:45 2027 GMT\n  hsts: false\n- host: docs.xrocket.exchange\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 03:40:41 2027 GMT\n  hsts: false\n- host: pay.api.xrocket.exchange\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 22:45:16 2027 GMT\n  hsts: null\ndomains:\n- domain: xrocket.exchange\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - xrocket.exchange.cdn.cloudflare.net.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xrocket-pay-api/security/xrocket-pay-api-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Cryptocurrency
- Payments
- Crypto payment gateway
- Telegram bots
- Digital Wallet
- Fintech
- Blockchain
- TON
- Cryptocurrency Exchange
- CEX
- Crypto Payments
- Trading
- Market Data
- Wallets
- Web3
- Ethereum
- Bitcoin
- Solana
- BNB Chain
- TRON
- Telegram-native
- bot platform
- P2P trading
---
