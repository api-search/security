---
api_specs:
- filename: reservoir-accounts-api-openapi.yml
  format: yaml
  label: Reservoir Accounts API
  slug: reservoir-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-accounts-api-openapi.yml
- filename: reservoir-activity-api-openapi.yml
  format: yaml
  label: Reservoir Activity API
  slug: reservoir-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-activity-api-openapi.yml
- filename: reservoir-attributes-api-openapi.yml
  format: yaml
  label: Reservoir Attributes API
  slug: reservoir-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-attributes-api-openapi.yml
- filename: reservoir-chain-api-openapi.yml
  format: yaml
  label: Reservoir Chain API
  slug: reservoir-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-chain-api-openapi.yml
- filename: reservoir-collections-api-openapi.yml
  format: yaml
  label: Reservoir Collections API
  slug: reservoir-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-collections-api-openapi.yml
- filename: reservoir-events-api-openapi.yml
  format: yaml
  label: Reservoir Events API
  slug: reservoir-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-events-api-openapi.yml
- filename: reservoir-manage-orders-api-openapi.yml
  format: yaml
  label: Reservoir Manage Orders API
  slug: reservoir-manage-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-manage-orders-api-openapi.yml
- filename: reservoir-management-api-openapi.yml
  format: yaml
  label: Reservoir Management API
  slug: reservoir-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-management-api-openapi.yml
- filename: reservoir-marketplace-api-openapi.yml
  format: yaml
  label: Reservoir Marketplace API
  slug: reservoir-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-marketplace-api-openapi.yml
- filename: reservoir-misc-api-openapi.yml
  format: yaml
  label: Reservoir Misc API
  slug: reservoir-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-misc-api-openapi.yml
- filename: reservoir-orders-api-openapi.yml
  format: yaml
  label: Reservoir Orders API
  slug: reservoir-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-orders-api-openapi.yml
- filename: reservoir-owners-api-openapi.yml
  format: yaml
  label: Reservoir Owners API
  slug: reservoir-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-owners-api-openapi.yml
- filename: reservoir-redirects-api-openapi.yml
  format: yaml
  label: Reservoir Redirects API
  slug: reservoir-redirects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-redirects-api-openapi.yml
- filename: reservoir-sales-api-openapi.yml
  format: yaml
  label: Reservoir Sales API
  slug: reservoir-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-sales-api-openapi.yml
- filename: reservoir-sources-api-openapi.yml
  format: yaml
  label: Reservoir Sources API
  slug: reservoir-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-sources-api-openapi.yml
- filename: reservoir-stats-api-openapi.yml
  format: yaml
  label: Reservoir Stats API
  slug: reservoir-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-stats-api-openapi.yml
- filename: reservoir-tokens-api-openapi.yml
  format: yaml
  label: Reservoir Tokens API
  slug: reservoir-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-tokens-api-openapi.yml
- filename: reservoir-transfers-api-openapi.yml
  format: yaml
  label: Reservoir Transfers API
  slug: reservoir-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-transfers-api-openapi.yml
- filename: reservoir-x-deprecated-api-openapi.yml
  format: yaml
  label: Reservoir X Deprecated API
  slug: reservoir-x-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reservoir/openapi/reservoir-x-deprecated-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reservoir.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reservoir.tools
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- host: reservoir.dev
  https: false
  https_record:
    present: false
- host: api.reservoir.tools
  https: false
  https_record:
    present: false
- host: api-polygon.reservoir.tools
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reservoir Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reservoir, probed live across 3 host(s) and 2 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Reservoir
provider_slug: reservoir
slug: reservoir-domain-security
source_filename: reservoir-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reservoir.dev\n  https_record:\n    present: false\n  https: false\n- host: api.reservoir.tools\n  https_record:\n    present: false\n  https: false\n- host: api-polygon.reservoir.tools\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: reservoir.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: reservoir.tools\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/reservoir/security/reservoir-domain-security.yml
summary_line: DMARC
tags:
- NFT
- Blockchain
- Marketplace
- Ethereum
- EVM
- Liquidity
- Order Book
- Web3
- DeFi
- Trading
- Data API
---
