---
api_specs:
- filename: morpho-actions-api-openapi.yml
  format: yaml
  label: Morpho Actions API
  slug: morpho-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-actions-api-openapi.yml
- filename: morpho-blocks-api-openapi.yml
  format: yaml
  label: Morpho Blocks API
  slug: morpho-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-blocks-api-openapi.yml
- filename: morpho-blue-api-openapi.yml
  format: yaml
  label: Morpho Blue API
  slug: morpho-blue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-blue-api-openapi.yml
- filename: morpho-books-api-openapi.yml
  format: yaml
  label: Morpho Books API
  slug: morpho-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-books-api-openapi.yml
- filename: morpho-chains-api-openapi.yml
  format: yaml
  label: Morpho Chains API
  slug: morpho-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-chains-api-openapi.yml
- filename: morpho-curators-api-openapi.yml
  format: yaml
  label: Morpho Curators API
  slug: morpho-curators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-curators-api-openapi.yml
- filename: morpho-markets-api-openapi.yml
  format: yaml
  label: Morpho Markets API
  slug: morpho-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-markets-api-openapi.yml
- filename: morpho-mempool-api-openapi.yml
  format: yaml
  label: Morpho Mempool API
  slug: morpho-mempool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-mempool-api-openapi.yml
- filename: morpho-midnight-api-openapi.yml
  format: yaml
  label: Morpho Midnight API
  slug: morpho-midnight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-midnight-api-openapi.yml
- filename: morpho-offer-groups-api-openapi.yml
  format: yaml
  label: Morpho Offer Groups API
  slug: morpho-offer-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-offer-groups-api-openapi.yml
- filename: morpho-oracles-api-openapi.yml
  format: yaml
  label: Morpho Oracles API
  slug: morpho-oracles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-oracles-api-openapi.yml
- filename: morpho-positions-api-openapi.yml
  format: yaml
  label: Morpho Positions API
  slug: morpho-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-positions-api-openapi.yml
- filename: morpho-token-api-openapi.yml
  format: yaml
  label: Morpho Token API
  slug: morpho-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-token-api-openapi.yml
- filename: morpho-tokens-api-openapi.yml
  format: yaml
  label: Morpho Tokens API
  slug: morpho-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-tokens-api-openapi.yml
- filename: morpho-transactions-api-openapi.yml
  format: yaml
  label: Morpho Transactions API
  slug: morpho-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-transactions-api-openapi.yml
- filename: morpho-vaults-v1-api-openapi.yml
  format: yaml
  label: Morpho Vaults V1 API
  slug: morpho-vaults-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-vaults-v1-api-openapi.yml
- filename: morpho-vaults-v2-api-openapi.yml
  format: yaml
  label: Morpho Vaults V2 API
  slug: morpho-vaults-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morpho/openapi/morpho-vaults-v2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: morpho.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Jan 27 07:19:29 2027 GMT
  host: morpho.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 09:42:53 2027 GMT
  host: docs.morpho.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: api.morpho.org
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Morpho Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Morpho, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Morpho
provider_slug: morpho
slug: morpho-domain-security
source_filename: morpho-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: morpho.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:19:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.morpho.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 09:42:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.morpho.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: morpho.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/morpho/security/morpho-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- DeFi
- Lending
- Borrowing
- Collateral
- Liquidations
- Rewards
- Markets
- Vault
- Web3
---
