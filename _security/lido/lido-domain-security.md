---
api_specs:
- filename: lido-apr-for-eth-and-steth-api-openapi.yml
  format: yaml
  label: Lido APR for Eth and stEth API
  slug: lido-apr-for-eth-and-steth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lido/openapi/lido-apr-for-eth-and-steth-api-openapi.yml
- filename: lido-estimate-api-openapi.yml
  format: yaml
  label: Lido Estimate API
  slug: lido-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lido/openapi/lido-estimate-api-openapi.yml
- filename: lido-nft-api-openapi.yml
  format: yaml
  label: Lido NFT API
  slug: lido-nft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lido/openapi/lido-nft-api-openapi.yml
- filename: lido-request-time-api-openapi.yml
  format: yaml
  label: Lido Request Time API
  slug: lido-request-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lido/openapi/lido-request-time-api-openapi.yml
- filename: lido-rewards-api-openapi.yml
  format: yaml
  label: Lido Rewards API
  slug: lido-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lido/openapi/lido-rewards-api-openapi.yml
- filename: lido-swap-rate-for-steth-and-wsteth-api-openapi.yml
  format: yaml
  label: Lido Swap rate for stETH and wstETH API
  slug: lido-swap-rate-for-steth-and-wsteth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lido/openapi/lido-swap-rate-for-steth-and-wsteth-api-openapi.yml
- filename: lido-validators-api-openapi.yml
  format: yaml
  label: Lido Validators API
  slug: lido-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lido/openapi/lido-validators-api-openapi.yml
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
  domain: lido.fi
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: thegraph.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 15:09:50 2027 GMT
  host: lido.fi
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Jan 20 15:33:49 2027 GMT
  host: docs.lido.fi
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 07:11:31 2027 GMT
  host: gateway-arbitrum.network.thegraph.com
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
name: Lido Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lido, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lido
provider_slug: lido
slug: lido-domain-security
source_filename: lido-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lido.fi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 15:09:50 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.lido.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 15:33:49 2027 GMT\n  hsts: false\n- host: gateway-arbitrum.network.thegraph.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 07:11:31 2027 GMT\n  hsts: false\ndomains:\n- domain: lido.fi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n\
  \  - openai\n  - slack\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: thegraph.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lido/security/lido-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Liquid Staking
- Ethereum
- Staking
- DeFi
- stETH
- wstETH
- Validator
- Node Operators
- DAO
- Governance
- LDO
- Oracle
- Open Source
- Web3
- Smart Contracts
- Distributed Validator Technology
- Community Staking Module
---
