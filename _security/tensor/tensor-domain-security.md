---
api_specs:
- filename: tensor-websocket-api-asyncapi.yml
  format: yaml
  label: Tensor WebSocket API
  slug: tensor-websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/tensor/asyncapi/tensor-websocket-api-asyncapi.yml
- filename: tensor-bids-api-openapi.yml
  format: yaml
  label: Tensor Bids API
  slug: tensor-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensor/openapi/tensor-bids-api-openapi.yml
- filename: tensor-collections-api-openapi.yml
  format: yaml
  label: Tensor Collections API
  slug: tensor-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensor/openapi/tensor-collections-api-openapi.yml
- filename: tensor-escrow-api-openapi.yml
  format: yaml
  label: Tensor Escrow API
  slug: tensor-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensor/openapi/tensor-escrow-api-openapi.yml
- filename: tensor-listings-api-openapi.yml
  format: yaml
  label: Tensor Listings API
  slug: tensor-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensor/openapi/tensor-listings-api-openapi.yml
- filename: tensor-pools-api-openapi.yml
  format: yaml
  label: Tensor Pools API
  slug: tensor-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensor/openapi/tensor-pools-api-openapi.yml
- filename: tensor-user-api-openapi.yml
  format: yaml
  label: Tensor User API
  slug: tensor-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensor/openapi/tensor-user-api-openapi.yml
- filename: tensor-utility-api-openapi.yml
  format: yaml
  label: Tensor Utility API
  slug: tensor-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensor/openapi/tensor-utility-api-openapi.yml
- filename: tensor-nfts-api-openapi.yml
  format: yaml
  label: Tensor NF Ts API
  slug: tensor-nfts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensor/openapi/tensor-nfts-api-openapi.yml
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
  domain: tensor.trade
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tensor.foundation
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 12:07:20 2027 GMT
  host: tensor.trade
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 00:49:27 2027 GMT
  host: www.tensor.foundation
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 20:13:56 2027 GMT
  host: dev.tensor.trade
  hsts: true
  hsts_max_age: 2592000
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
name: Tensor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tensor, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tensor
provider_slug: tensor
slug: tensor-domain-security
source_filename: tensor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tensor.trade\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:07:20 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: www.tensor.foundation\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 00:49:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dev.tensor.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:13:56 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: tensor.trade\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: tensor.foundation\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tensor/security/tensor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- NFT
- Marketplace
- Solana
- Blockchain
- Web3
- Cryptocurrency
- Trading
- DAO
- DeFi
- AMM
- Real-Time
---
