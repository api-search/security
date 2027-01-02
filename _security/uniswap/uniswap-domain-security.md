---
api_specs:
- filename: uniswap-approval-api-openapi.yml
  format: yaml
  label: Uniswap Approval API
  slug: uniswap-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniswap/openapi/uniswap-approval-api-openapi.yml
- filename: uniswap-limitorderquote-api-openapi.yml
  format: yaml
  label: Uniswap LimitOrderQuote API
  slug: uniswap-limitorderquote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniswap/openapi/uniswap-limitorderquote-api-openapi.yml
- filename: uniswap-liquidity-api-openapi.yml
  format: yaml
  label: Uniswap Liquidity API
  slug: uniswap-liquidity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniswap/openapi/uniswap-liquidity-api-openapi.yml
- filename: uniswap-order-api-openapi.yml
  format: yaml
  label: Uniswap Order API
  slug: uniswap-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniswap/openapi/uniswap-order-api-openapi.yml
- filename: uniswap-plan-api-openapi.yml
  format: yaml
  label: Uniswap Plan API
  slug: uniswap-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniswap/openapi/uniswap-plan-api-openapi.yml
- filename: uniswap-quote-api-openapi.yml
  format: yaml
  label: Uniswap Quote API
  slug: uniswap-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniswap/openapi/uniswap-quote-api-openapi.yml
- filename: uniswap-send-api-openapi.yml
  format: yaml
  label: Uniswap Send API
  slug: uniswap-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniswap/openapi/uniswap-send-api-openapi.yml
- filename: uniswap-swap-api-openapi.yml
  format: yaml
  label: Uniswap Swap API
  slug: uniswap-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniswap/openapi/uniswap-swap-api-openapi.yml
- filename: uniswap-swappabletokens-api-openapi.yml
  format: yaml
  label: Uniswap SwappableTokens API
  slug: uniswap-swappabletokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniswap/openapi/uniswap-swappabletokens-api-openapi.yml
- filename: uniswap-wallet-api-openapi.yml
  format: yaml
  label: Uniswap Wallet API
  slug: uniswap-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniswap/openapi/uniswap-wallet-api-openapi.yml
- filename: uniswap-walletcheckdelegation-api-openapi.yml
  format: yaml
  label: Uniswap WalletCheckDelegation API
  slug: uniswap-walletcheckdelegation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniswap/openapi/uniswap-walletcheckdelegation-api-openapi.yml
- filename: uniswap-walletencode7702-api-openapi.yml
  format: yaml
  label: Uniswap WalletEncode7702 API
  slug: uniswap-walletencode7702-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniswap/openapi/uniswap-walletencode7702-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "acm-validations.aws"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: uniswap.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
  - openai
  - postman
hosts:
- cert_expires: May 20 00:15:31 2027 GMT
  host: uniswap.org
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: May 23 23:06:02 2027 GMT
  host: developers.uniswap.org
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: May 23 22:42:02 2027 GMT
  host: docs.uniswap.org
  hsts: true
  hsts_max_age: 63072000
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
name: Uniswap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uniswap, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Uniswap
provider_slug: uniswap
slug: uniswap-domain-security
source_filename: uniswap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uniswap.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 00:15:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.uniswap.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:06:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.uniswap.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 22:42:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: uniswap.org\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0\
  \ issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"acm-validations.aws\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uniswap/security/uniswap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Cryptocurrency
- DeFi
- Decentralized Exchange
- Liquidity
- Swap
- Ethereum
---
