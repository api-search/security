---
api_specs:
- filename: flow-blockchain-accounts-api-openapi.yml
  format: yaml
  label: Flow Accounts API
  slug: flow-blockchain-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flow-blockchain/openapi/flow-blockchain-accounts-api-openapi.yml
- filename: flow-blockchain-blocks-api-openapi.yml
  format: yaml
  label: Flow Blocks API
  slug: flow-blockchain-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flow-blockchain/openapi/flow-blockchain-blocks-api-openapi.yml
- filename: flow-blockchain-collections-api-openapi.yml
  format: yaml
  label: Flow Collections API
  slug: flow-blockchain-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flow-blockchain/openapi/flow-blockchain-collections-api-openapi.yml
- filename: flow-blockchain-events-api-openapi.yml
  format: yaml
  label: Flow Events API
  slug: flow-blockchain-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flow-blockchain/openapi/flow-blockchain-events-api-openapi.yml
- filename: flow-blockchain-execution-receipts-api-openapi.yml
  format: yaml
  label: Flow Execution Receipts API
  slug: flow-blockchain-execution-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flow-blockchain/openapi/flow-blockchain-execution-receipts-api-openapi.yml
- filename: flow-blockchain-execution-results-api-openapi.yml
  format: yaml
  label: Flow Execution Results API
  slug: flow-blockchain-execution-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flow-blockchain/openapi/flow-blockchain-execution-results-api-openapi.yml
- filename: flow-blockchain-network-api-openapi.yml
  format: yaml
  label: Flow Network API
  slug: flow-blockchain-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flow-blockchain/openapi/flow-blockchain-network-api-openapi.yml
- filename: flow-blockchain-nodeversioninfo-api-openapi.yml
  format: yaml
  label: Flow NodeVersionInfo API
  slug: flow-blockchain-nodeversioninfo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flow-blockchain/openapi/flow-blockchain-nodeversioninfo-api-openapi.yml
- filename: flow-blockchain-scripts-api-openapi.yml
  format: yaml
  label: Flow Scripts API
  slug: flow-blockchain-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flow-blockchain/openapi/flow-blockchain-scripts-api-openapi.yml
- filename: flow-blockchain-subscribe-events-api-openapi.yml
  format: yaml
  label: Flow Subscribe events API
  slug: flow-blockchain-subscribe-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flow-blockchain/openapi/flow-blockchain-subscribe-events-api-openapi.yml
- filename: flow-blockchain-transactions-api-openapi.yml
  format: yaml
  label: Flow Transactions API
  slug: flow-blockchain-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flow-blockchain/openapi/flow-blockchain-transactions-api-openapi.yml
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
  domain: flow.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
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
  domain: onflow.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 07:36:59 2027 GMT
  host: flow.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 10:44:23 2027 GMT
  host: developers.flow.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 20:32:35 2027 GMT
  host: rest-mainnet.onflow.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Flow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flow, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Flow
provider_slug: flow-blockchain
slug: flow-blockchain-domain-security
source_filename: flow-blockchain-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:36:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.flow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 10:44:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: rest-mainnet.onflow.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 20:32:35 2027 GMT\n  hsts: null\ndomains:\n- domain: flow.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ onflow.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flow-blockchain/security/flow-blockchain-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- NFT
- Games
- DeFi
- Layer 1
- Cadence
- Smart Contracts
- Web3
---
