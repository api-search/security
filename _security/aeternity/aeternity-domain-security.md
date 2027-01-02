---
api_specs:
- filename: aeternity-accounts-api-openapi.yml
  format: yaml
  label: Aeternity Accounts API
  slug: aeternity-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-accounts-api-openapi.yml
- filename: aeternity-aex141-api-openapi.yml
  format: yaml
  label: Aeternity Aex141 API
  slug: aeternity-aex141-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-aex141-api-openapi.yml
- filename: aeternity-aex9-api-openapi.yml
  format: yaml
  label: Aeternity Aex9 API
  slug: aeternity-aex9-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-aex9-api-openapi.yml
- filename: aeternity-channels-api-openapi.yml
  format: yaml
  label: Aeternity Channels API
  slug: aeternity-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-channels-api-openapi.yml
- filename: aeternity-contracts-api-openapi.yml
  format: yaml
  label: Aeternity Contracts API
  slug: aeternity-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-contracts-api-openapi.yml
- filename: aeternity-dex-api-openapi.yml
  format: yaml
  label: Aeternity Dex API
  slug: aeternity-dex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-dex-api-openapi.yml
- filename: aeternity-external-api-openapi.yml
  format: yaml
  label: Aeternity External API
  slug: aeternity-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-external-api-openapi.yml
- filename: aeternity-hyperchain-api-openapi.yml
  format: yaml
  label: Aeternity Hyperchain API
  slug: aeternity-hyperchain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-hyperchain-api-openapi.yml
- filename: aeternity-internal-api-openapi.yml
  format: yaml
  label: Aeternity Internal API
  slug: aeternity-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-internal-api-openapi.yml
- filename: aeternity-key-blocks-api-openapi.yml
  format: yaml
  label: Aeternity Key Blocks API
  slug: aeternity-key-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-key-blocks-api-openapi.yml
- filename: aeternity-micro-blocks-api-openapi.yml
  format: yaml
  label: Aeternity Micro Blocks API
  slug: aeternity-micro-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-micro-blocks-api-openapi.yml
- filename: aeternity-names-api-openapi.yml
  format: yaml
  label: Aeternity Names API
  slug: aeternity-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-names-api-openapi.yml
- filename: aeternity-oracles-api-openapi.yml
  format: yaml
  label: Aeternity Oracles API
  slug: aeternity-oracles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-oracles-api-openapi.yml
- filename: aeternity-stats-api-openapi.yml
  format: yaml
  label: Aeternity Stats API
  slug: aeternity-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-stats-api-openapi.yml
- filename: aeternity-status-api-openapi.yml
  format: yaml
  label: Aeternity Status API
  slug: aeternity-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-status-api-openapi.yml
- filename: aeternity-transactions-api-openapi.yml
  format: yaml
  label: Aeternity Transactions API
  slug: aeternity-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-transactions-api-openapi.yml
- filename: aeternity-transfers-api-openapi.yml
  format: yaml
  label: Aeternity Transfers API
  slug: aeternity-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeternity/openapi/aeternity-transfers-api-openapi.yml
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
  domain: aeternity.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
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
  dnssec_validated: false
  domain: aeternity.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 14:33:43 2027 GMT
  host: aeternity.com
  hsts: false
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
- cert_expires: Jan 20 04:44:18 2027 GMT
  host: api-docs.aeternity.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 05:18:56 2027 GMT
  host: mainnet.aeternity.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aeternity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aeternity, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Aeternity
provider_slug: aeternity
slug: aeternity-domain-security
source_filename: aeternity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aeternity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 14:33:43 2027 GMT\n  hsts: false\n- host: api-docs.aeternity.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 04:44:18 2027 GMT\n  hsts: false\n- host: mainnet.aeternity.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 05:18:56 2027 GMT\n  hsts: null\ndomains:\n- domain: aeternity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: aeternity.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aeternity/security/aeternity-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Blockchain
- Layer 1
- Smart Contracts
- Cryptocurrency
- Web3
- Distributed Ledger
- Open Source
- GraphQL
- State Channels
- Oracle
- Naming System
- Developer Tools
- Real-Time
---
