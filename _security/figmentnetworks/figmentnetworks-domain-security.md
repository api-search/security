---
api_specs:
- filename: figmentnetworks-addresses-api-openapi.yml
  format: yaml
  label: Figment Addresses API
  slug: figmentnetworks-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-addresses-api-openapi.yml
- filename: figmentnetworks-avalanche-api-openapi.yml
  format: yaml
  label: Figment Avalanche API
  slug: figmentnetworks-avalanche-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-avalanche-api-openapi.yml
- filename: figmentnetworks-blockfrost-projects-api-openapi.yml
  format: yaml
  label: Figment Blockfrost Projects API
  slug: figmentnetworks-blockfrost-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-blockfrost-projects-api-openapi.yml
- filename: figmentnetworks-cardano-api-openapi.yml
  format: yaml
  label: Figment Cardano API
  slug: figmentnetworks-cardano-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-cardano-api-openapi.yml
- filename: figmentnetworks-cosmos-api-openapi.yml
  format: yaml
  label: Figment Cosmos API
  slug: figmentnetworks-cosmos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-cosmos-api-openapi.yml
- filename: figmentnetworks-ethereum-api-openapi.yml
  format: yaml
  label: Figment Ethereum API
  slug: figmentnetworks-ethereum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-ethereum-api-openapi.yml
- filename: figmentnetworks-near-api-openapi.yml
  format: yaml
  label: Figment NEAR API
  slug: figmentnetworks-near-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-near-api-openapi.yml
- filename: figmentnetworks-polkadot-api-openapi.yml
  format: yaml
  label: Figment Polkadot API
  slug: figmentnetworks-polkadot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-polkadot-api-openapi.yml
- filename: figmentnetworks-polygon-api-openapi.yml
  format: yaml
  label: Figment Polygon API
  slug: figmentnetworks-polygon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-polygon-api-openapi.yml
- filename: figmentnetworks-rewards-api-openapi.yml
  format: yaml
  label: Figment Rewards API
  slug: figmentnetworks-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-rewards-api-openapi.yml
- filename: figmentnetworks-solana-api-openapi.yml
  format: yaml
  label: Figment Solana API
  slug: figmentnetworks-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-solana-api-openapi.yml
- filename: figmentnetworks-stablecoins-api-openapi.yml
  format: yaml
  label: Figment Stablecoins API
  slug: figmentnetworks-stablecoins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-stablecoins-api-openapi.yml
- filename: figmentnetworks-statements-api-openapi.yml
  format: yaml
  label: Figment Statements API
  slug: figmentnetworks-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-statements-api-openapi.yml
- filename: figmentnetworks-sui-api-openapi.yml
  format: yaml
  label: Figment Sui API
  slug: figmentnetworks-sui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-sui-api-openapi.yml
- filename: figmentnetworks-validators-api-openapi.yml
  format: yaml
  label: Figment Validators API
  slug: figmentnetworks-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-validators-api-openapi.yml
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
  domain: figment.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - postman
hosts:
- cert_expires: Mar  4 01:12:51 2027 GMT
  host: docs.figment.io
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
- cert_expires: Jun  3 00:10:41 2027 GMT
  host: api.figment.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Figment Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Figment, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Figment
provider_slug: figmentnetworks
slug: figmentnetworks-domain-security
source_filename: figmentnetworks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.figment.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:12:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.figment.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 00:10:41 2027 GMT\n  hsts: null\ndomains:\n- domain: figment.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/figmentnetworks/security/figmentnetworks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Staking
- Developers
- Ethereum
- Solana
- Polkadot
---
