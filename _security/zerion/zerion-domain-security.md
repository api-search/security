---
api_specs:
- filename: zerion-chains-api-openapi.yml
  format: yaml
  label: Zerion Chains API
  slug: zerion-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerion/openapi/zerion-chains-api-openapi.yml
- filename: zerion-dapps-api-openapi.yml
  format: yaml
  label: Zerion Dapps API
  slug: zerion-dapps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerion/openapi/zerion-dapps-api-openapi.yml
- filename: zerion-fungibles-api-openapi.yml
  format: yaml
  label: Zerion Fungibles API
  slug: zerion-fungibles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerion/openapi/zerion-fungibles-api-openapi.yml
- filename: zerion-gas-api-openapi.yml
  format: yaml
  label: Zerion Gas API
  slug: zerion-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerion/openapi/zerion-gas-api-openapi.yml
- filename: zerion-subscriptions-to-transactions-api-openapi.yml
  format: yaml
  label: Zerion subscriptions to transactions API
  slug: zerion-subscriptions-to-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerion/openapi/zerion-subscriptions-to-transactions-api-openapi.yml
- filename: zerion-swap-api-openapi.yml
  format: yaml
  label: Zerion Swap API
  slug: zerion-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerion/openapi/zerion-swap-api-openapi.yml
- filename: zerion-wallet-sets-api-openapi.yml
  format: yaml
  label: Zerion wallet sets API
  slug: zerion-wallet-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerion/openapi/zerion-wallet-sets-api-openapi.yml
- filename: zerion-wallets-api-openapi.yml
  format: yaml
  label: Zerion Wallets API
  slug: zerion-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerion/openapi/zerion-wallets-api-openapi.yml
- filename: zerion-nfts-api-openapi.yml
  format: yaml
  label: Zerion Nfts API
  slug: zerion-nfts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerion/openapi/zerion-nfts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zerion.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - stripe
hosts:
- cert_expires: Feb  5 09:48:13 2027 GMT
  host: www.zerion.io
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
- cert_expires: Jan 29 16:34:30 2027 GMT
  host: developers.zerion.io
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
- cert_expires: Feb  5 09:48:13 2027 GMT
  host: api.zerion.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zerion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zerion, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zerion
provider_slug: zerion
slug: zerion-domain-security
source_filename: zerion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zerion.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 09:48:13 2027 GMT\n  hsts: false\n- host: developers.zerion.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:34:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.zerion.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 09:48:13 2027 GMT\n  hsts: false\ndomains:\n- domain: zerion.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n\
  \  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zerion/security/zerion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Web3
- Blockchain
- Cryptocurrency
- DeFi
- Wallets
- NFT
- Ethereum
- Solana
- Portfolio
- On-Chain Data
- Transaction
---
