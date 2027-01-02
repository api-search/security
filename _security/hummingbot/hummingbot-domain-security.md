---
api_specs:
- filename: hummingbot-chain-ethereum-api-openapi.yml
  format: yaml
  label: Hummingbot /chain/ethereum API
  slug: hummingbot-chain-ethereum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-chain-ethereum-api-openapi.yml
- filename: hummingbot-chain-solana-api-openapi.yml
  format: yaml
  label: Hummingbot /chain/solana API
  slug: hummingbot-chain-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-chain-solana-api-openapi.yml
- filename: hummingbot-config-api-openapi.yml
  format: yaml
  label: Hummingbot /config API
  slug: hummingbot-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-config-api-openapi.yml
- filename: hummingbot-connector-0x-api-openapi.yml
  format: yaml
  label: Hummingbot /connector/0x API
  slug: hummingbot-connector-0x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-connector-0x-api-openapi.yml
- filename: hummingbot-connector-jupiter-api-openapi.yml
  format: yaml
  label: Hummingbot /connector/jupiter API
  slug: hummingbot-connector-jupiter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-connector-jupiter-api-openapi.yml
- filename: hummingbot-connector-meteora-api-openapi.yml
  format: yaml
  label: Hummingbot /connector/meteora API
  slug: hummingbot-connector-meteora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-connector-meteora-api-openapi.yml
- filename: hummingbot-connector-orca-api-openapi.yml
  format: yaml
  label: Hummingbot /connector/orca API
  slug: hummingbot-connector-orca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-connector-orca-api-openapi.yml
- filename: hummingbot-connector-pancakeswap-api-openapi.yml
  format: yaml
  label: Hummingbot /connector/pancakeswap API
  slug: hummingbot-connector-pancakeswap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-connector-pancakeswap-api-openapi.yml
- filename: hummingbot-connector-pancakeswap-sol-api-openapi.yml
  format: yaml
  label: Hummingbot /connector/pancakeswap-sol API
  slug: hummingbot-connector-pancakeswap-sol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-connector-pancakeswap-sol-api-openapi.yml
- filename: hummingbot-connector-raydium-api-openapi.yml
  format: yaml
  label: Hummingbot /connector/raydium API
  slug: hummingbot-connector-raydium-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-connector-raydium-api-openapi.yml
- filename: hummingbot-connector-uniswap-api-openapi.yml
  format: yaml
  label: Hummingbot /connector/uniswap API
  slug: hummingbot-connector-uniswap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-connector-uniswap-api-openapi.yml
- filename: hummingbot-pools-api-openapi.yml
  format: yaml
  label: Hummingbot /pools API
  slug: hummingbot-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-pools-api-openapi.yml
- filename: hummingbot-tokens-api-openapi.yml
  format: yaml
  label: Hummingbot /tokens API
  slug: hummingbot-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-tokens-api-openapi.yml
- filename: hummingbot-trading-clmm-api-openapi.yml
  format: yaml
  label: Hummingbot /trading/clmm API
  slug: hummingbot-trading-clmm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-trading-clmm-api-openapi.yml
- filename: hummingbot-trading-swap-api-openapi.yml
  format: yaml
  label: Hummingbot /trading/swap API
  slug: hummingbot-trading-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-trading-swap-api-openapi.yml
- filename: hummingbot-wallet-api-openapi.yml
  format: yaml
  label: Hummingbot /wallet API
  slug: hummingbot-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hummingbot/openapi/hummingbot-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: hummingbot.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hummingbot.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- host: hummingbot.io
  https: false
  https_record:
    present: false
- cert_expires: Jan 31 13:30:41 2027 GMT
  host: hummingbot.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hummingbot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hummingbot, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Hummingbot
provider_slug: hummingbot
slug: hummingbot-domain-security
source_filename: hummingbot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hummingbot.io\n  https_record:\n    present: false\n  https: false\n- host: hummingbot.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:30:41 2027 GMT\n  hsts: false\ndomains:\n- domain: hummingbot.io\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: hummingbot.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hummingbot/security/hummingbot-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cryptocurrency
- Trading
- Blockchain
- DeFi
- Decentralized Exchange
- Open Source
- Market Making
- Algorithmic Trading
- Bots
---
