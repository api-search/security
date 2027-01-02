---
api_specs:
- filename: rocket-pool-auction-api-openapi.yml
  format: yaml
  label: Rocket Pool Auction API
  slug: rocket-pool-auction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-auction-api-openapi.yml
- filename: rocket-pool-deposit-api-openapi.yml
  format: yaml
  label: Rocket Pool Deposit API
  slug: rocket-pool-deposit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-deposit-api-openapi.yml
- filename: rocket-pool-megapool-api-openapi.yml
  format: yaml
  label: Rocket Pool Megapool API
  slug: rocket-pool-megapool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-megapool-api-openapi.yml
- filename: rocket-pool-minipool-api-openapi.yml
  format: yaml
  label: Rocket Pool Minipool API
  slug: rocket-pool-minipool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-minipool-api-openapi.yml
- filename: rocket-pool-network-api-openapi.yml
  format: yaml
  label: Rocket Pool Network API
  slug: rocket-pool-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-network-api-openapi.yml
- filename: rocket-pool-node-api-openapi.yml
  format: yaml
  label: Rocket Pool Node API
  slug: rocket-pool-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-node-api-openapi.yml
- filename: rocket-pool-oracledao-api-openapi.yml
  format: yaml
  label: Rocket Pool OracleDAO API
  slug: rocket-pool-oracledao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-oracledao-api-openapi.yml
- filename: rocket-pool-protocoldao-api-openapi.yml
  format: yaml
  label: Rocket Pool ProtocolDAO API
  slug: rocket-pool-protocoldao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-protocoldao-api-openapi.yml
- filename: rocket-pool-queue-api-openapi.yml
  format: yaml
  label: Rocket Pool Queue API
  slug: rocket-pool-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-queue-api-openapi.yml
- filename: rocket-pool-rewards-api-openapi.yml
  format: yaml
  label: Rocket Pool Rewards API
  slug: rocket-pool-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-rewards-api-openapi.yml
- filename: rocket-pool-service-api-openapi.yml
  format: yaml
  label: Rocket Pool Service API
  slug: rocket-pool-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-service-api-openapi.yml
- filename: rocket-pool-settings-api-openapi.yml
  format: yaml
  label: Rocket Pool Settings API
  slug: rocket-pool-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-settings-api-openapi.yml
- filename: rocket-pool-tokens-api-openapi.yml
  format: yaml
  label: Rocket Pool Tokens API
  slug: rocket-pool-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-tokens-api-openapi.yml
- filename: rocket-pool-wallet-api-openapi.yml
  format: yaml
  label: Rocket Pool Wallet API
  slug: rocket-pool-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocket-pool/openapi/rocket-pool-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: rocketpool.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: rocketpool.example
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 09:01:06 2027 GMT
  host: rocketpool.net
  hsts: true
  hsts_max_age: 2592000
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
- host: protocol.rocketpool.example
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rocket Pool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rocket Pool, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Rocket Pool
provider_slug: rocket-pool
slug: rocket-pool-domain-security
source_filename: rocket-pool-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rocketpool.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:01:06 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: protocol.rocketpool.example\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: rocketpool.net\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: rocketpool.example\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rocket-pool/security/rocket-pool-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Ethereum
- Liquid Staking
- Proof of Stake
- DeFi
- Smart Contracts
- Node Operators
- Validator
- Reth
- RPL
- Minipool
- Decentralized Finance
- Decentralized Governance
- DAO
- Web3
---
