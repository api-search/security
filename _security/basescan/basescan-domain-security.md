---
api_specs:
- filename: basescan-accounts-api-openapi.yml
  format: yaml
  label: Basescan Accounts API
  slug: basescan-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basescan/openapi/basescan-accounts-api-openapi.yml
- filename: basescan-api-pro-endpoints-api-openapi.yml
  format: yaml
  label: Basescan API PRO Endpoints API
  slug: basescan-api-pro-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basescan/openapi/basescan-api-pro-endpoints-api-openapi.yml
- filename: basescan-blocks-api-openapi.yml
  format: yaml
  label: Basescan Blocks API
  slug: basescan-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basescan/openapi/basescan-blocks-api-openapi.yml
- filename: basescan-contracts-api-openapi.yml
  format: yaml
  label: Basescan Contracts API
  slug: basescan-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basescan/openapi/basescan-contracts-api-openapi.yml
- filename: basescan-gas-tracker-api-openapi.yml
  format: yaml
  label: Basescan Gas Tracker API
  slug: basescan-gas-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basescan/openapi/basescan-gas-tracker-api-openapi.yml
- filename: basescan-geth-parity-proxy-api-openapi.yml
  format: yaml
  label: Basescan Geth/Parity Proxy API
  slug: basescan-geth-parity-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basescan/openapi/basescan-geth-parity-proxy-api-openapi.yml
- filename: basescan-logs-api-openapi.yml
  format: yaml
  label: Basescan Logs API
  slug: basescan-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basescan/openapi/basescan-logs-api-openapi.yml
- filename: basescan-stats-api-openapi.yml
  format: yaml
  label: Basescan Stats API
  slug: basescan-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basescan/openapi/basescan-stats-api-openapi.yml
- filename: basescan-tokens-api-openapi.yml
  format: yaml
  label: Basescan Tokens API
  slug: basescan-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basescan/openapi/basescan-tokens-api-openapi.yml
- filename: basescan-transactions-api-openapi.yml
  format: yaml
  label: Basescan Transactions API
  slug: basescan-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basescan/openapi/basescan-transactions-api-openapi.yml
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
  domain: basescan.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 20:04:29 2027 GMT
  host: basescan.org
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
- cert_expires: Jan 21 20:04:29 2027 GMT
  host: docs.basescan.org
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
- cert_expires: Jan 21 20:04:29 2027 GMT
  host: api.basescan.org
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
name: Basescan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Basescan, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Basescan
provider_slug: basescan
slug: basescan-domain-security
source_filename: basescan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: basescan.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:04:29 2027 GMT\n  hsts: null\n- host: docs.basescan.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:04:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.basescan.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:04:29 2027 GMT\n  hsts: null\ndomains:\n- domain: basescan.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n\
  \  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/basescan/security/basescan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Blockchain
- Base
- Layer 2
- Explorer
- Ethereum
- EVM
- Transaction
- Tokens
- Smart Contracts
---
