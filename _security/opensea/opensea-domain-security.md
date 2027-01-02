---
api_specs:
- filename: opensea-account-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Account Endpoints API
  slug: opensea-account-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-account-endpoints-api-openapi.yml
- filename: opensea-analytics-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Analytics Endpoints API
  slug: opensea-analytics-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-analytics-endpoints-api-openapi.yml
- filename: opensea-auth-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Auth Endpoints API
  slug: opensea-auth-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-auth-endpoints-api-openapi.yml
- filename: opensea-chain-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Chain Endpoints API
  slug: opensea-chain-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-chain-endpoints-api-openapi.yml
- filename: opensea-collection-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Collection Endpoints API
  slug: opensea-collection-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-collection-endpoints-api-openapi.yml
- filename: opensea-contract-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Contract Endpoints API
  slug: opensea-contract-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-contract-endpoints-api-openapi.yml
- filename: opensea-drops-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Drops Endpoints API
  slug: opensea-drops-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-drops-endpoints-api-openapi.yml
- filename: opensea-listing-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Listing Endpoints API
  slug: opensea-listing-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-listing-endpoints-api-openapi.yml
- filename: opensea-nft-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea NFT Endpoints API
  slug: opensea-nft-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-nft-endpoints-api-openapi.yml
- filename: opensea-offer-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Offer Endpoints API
  slug: opensea-offer-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-offer-endpoints-api-openapi.yml
- filename: opensea-order-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Order Endpoints API
  slug: opensea-order-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-order-endpoints-api-openapi.yml
- filename: opensea-search-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Search Endpoints API
  slug: opensea-search-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-search-endpoints-api-openapi.yml
- filename: opensea-swap-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Swap Endpoints API
  slug: opensea-swap-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-swap-endpoints-api-openapi.yml
- filename: opensea-token-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Token Endpoints API
  slug: opensea-token-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-token-endpoints-api-openapi.yml
- filename: opensea-tool-endpoints-beta-api-openapi.yml
  format: yaml
  label: OpenSea Tool Endpoints [Beta] API
  slug: opensea-tool-endpoints-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-tool-endpoints-beta-api-openapi.yml
- filename: opensea-transaction-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Transaction Endpoints API
  slug: opensea-transaction-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-transaction-endpoints-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: opensea.io
    published: true
  dnssec: true
  dnssec_validated: false
  domain: opensea.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - slack
hosts:
- cert_expires: Feb 12 22:58:23 2027 GMT
  host: www.opensea.io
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
- cert_expires: Feb  9 19:03:46 2027 GMT
  host: docs.opensea.io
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
- cert_expires: Feb 12 22:58:23 2027 GMT
  host: stream-api.opensea.io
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
name: OpenSea Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenSea, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: OpenSea
provider_slug: opensea
slug: opensea-domain-security
source_filename: opensea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opensea.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:58:23 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.opensea.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 19:03:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: stream-api.opensea.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:58:23 2027 GMT\n  hsts: null\ndomains:\n- domain: opensea.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: opensea.io\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/opensea/security/opensea-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- NFT
- Marketplace
- Web3
- Blockchain
- Trading
- Digital Assets
- A2A
- Ethereum
---
