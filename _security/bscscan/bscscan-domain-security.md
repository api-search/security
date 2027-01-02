---
api_specs:
- filename: bscscan-accounts-api-openapi.yml
  format: yaml
  label: BscScan Accounts API
  slug: bscscan-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bscscan/openapi/bscscan-accounts-api-openapi.yml
- filename: bscscan-api-pro-endpoints-api-openapi.yml
  format: yaml
  label: BscScan API PRO Endpoints API
  slug: bscscan-api-pro-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bscscan/openapi/bscscan-api-pro-endpoints-api-openapi.yml
- filename: bscscan-blocks-api-openapi.yml
  format: yaml
  label: BscScan Blocks API
  slug: bscscan-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bscscan/openapi/bscscan-blocks-api-openapi.yml
- filename: bscscan-contracts-api-openapi.yml
  format: yaml
  label: BscScan Contracts API
  slug: bscscan-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bscscan/openapi/bscscan-contracts-api-openapi.yml
- filename: bscscan-gas-tracker-api-openapi.yml
  format: yaml
  label: BscScan Gas Tracker API
  slug: bscscan-gas-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bscscan/openapi/bscscan-gas-tracker-api-openapi.yml
- filename: bscscan-geth-parity-proxy-api-openapi.yml
  format: yaml
  label: BscScan Geth/Parity Proxy API
  slug: bscscan-geth-parity-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bscscan/openapi/bscscan-geth-parity-proxy-api-openapi.yml
- filename: bscscan-logs-api-openapi.yml
  format: yaml
  label: BscScan Logs API
  slug: bscscan-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bscscan/openapi/bscscan-logs-api-openapi.yml
- filename: bscscan-stats-api-openapi.yml
  format: yaml
  label: BscScan Stats API
  slug: bscscan-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bscscan/openapi/bscscan-stats-api-openapi.yml
- filename: bscscan-tokens-api-openapi.yml
  format: yaml
  label: BscScan Tokens API
  slug: bscscan-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bscscan/openapi/bscscan-tokens-api-openapi.yml
- filename: bscscan-transactions-api-openapi.yml
  format: yaml
  label: BscScan Transactions API
  slug: bscscan-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bscscan/openapi/bscscan-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bscscan.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 23:58:59 2027 GMT
  host: bscscan.com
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
- cert_expires: Feb 13 23:58:59 2027 GMT
  host: api.bscscan.com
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
- cert_expires: Feb 13 23:58:59 2027 GMT
  host: api-testnet.bscscan.com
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
name: BscScan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BscScan, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: BscScan
provider_slug: bscscan
slug: bscscan-domain-security
source_filename: bscscan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bscscan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:58:59 2027 GMT\n  hsts: null\n- host: api.bscscan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:58:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-testnet.bscscan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:58:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bscscan.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  -\
  \ google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bscscan/security/bscscan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Blockchain
- Block Explorer
- BNB Smart Chain
- BSC
- BEP-20
- Transaction
- Smart Contracts
- DeFi
- EVM
---
