---
api_specs:
- filename: blockscout-addresses-api-openapi.yml
  format: yaml
  label: Blockscout Addresses API
  slug: blockscout-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-addresses-api-openapi.yml
- filename: blockscout-blocks-api-openapi.yml
  format: yaml
  label: Blockscout Blocks API
  slug: blockscout-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-blocks-api-openapi.yml
- filename: blockscout-celestiaservice-api-openapi.yml
  format: yaml
  label: Blockscout CelestiaService API
  slug: blockscout-celestiaservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-celestiaservice-api-openapi.yml
- filename: blockscout-config-api-openapi.yml
  format: yaml
  label: Blockscout Config API
  slug: blockscout-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-config-api-openapi.yml
- filename: blockscout-internal-transactions-api-openapi.yml
  format: yaml
  label: Blockscout Internal Transactions API
  slug: blockscout-internal-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-internal-transactions-api-openapi.yml
- filename: blockscout-main-page-api-openapi.yml
  format: yaml
  label: Blockscout Main Page API
  slug: blockscout-main-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-main-page-api-openapi.yml
- filename: blockscout-proxy-api-openapi.yml
  format: yaml
  label: Blockscout Proxy API
  slug: blockscout-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-proxy-api-openapi.yml
- filename: blockscout-search-api-openapi.yml
  format: yaml
  label: Blockscout Search API
  slug: blockscout-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-search-api-openapi.yml
- filename: blockscout-smart-contracts-api-openapi.yml
  format: yaml
  label: Blockscout Smart Contracts API
  slug: blockscout-smart-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-smart-contracts-api-openapi.yml
- filename: blockscout-stats-api-openapi.yml
  format: yaml
  label: Blockscout Stats API
  slug: blockscout-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-stats-api-openapi.yml
- filename: blockscout-token-transfers-api-openapi.yml
  format: yaml
  label: Blockscout Token Transfers API
  slug: blockscout-token-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-token-transfers-api-openapi.yml
- filename: blockscout-tokens-api-openapi.yml
  format: yaml
  label: Blockscout Tokens API
  slug: blockscout-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-tokens-api-openapi.yml
- filename: blockscout-transactions-api-openapi.yml
  format: yaml
  label: Blockscout Transactions API
  slug: blockscout-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-transactions-api-openapi.yml
- filename: blockscout-withdrawals-api-openapi.yml
  format: yaml
  label: Blockscout Withdrawals API
  slug: blockscout-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockscout/openapi/blockscout-withdrawals-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: blockscout.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
  - slack
hosts:
- cert_expires: Feb 26 16:05:40 2027 GMT
  host: www.blockscout.com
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
- cert_expires: Feb 26 16:05:40 2027 GMT
  host: docs.blockscout.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 26 16:05:40 2027 GMT
  host: eth.blockscout.com
  hsts: true
  hsts_max_age: 31536000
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
name: Blockscout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blockscout, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Blockscout
provider_slug: blockscout
slug: blockscout-domain-security
source_filename: blockscout-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blockscout.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:05:40 2027 GMT\n  hsts: null\n- host: docs.blockscout.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:05:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: eth.blockscout.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:05:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: blockscout.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - google\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blockscout/security/blockscout-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockscout
- Web3
- Explorer
- Open Source
- EVM
- Multi-Chain
- GraphQL
- REST
- Etherscan-Compatible
- MCP
- Agent Skills
- x402
- Agent-Native
---
