---
api_specs:
- filename: angle-allowances-api-openapi.yml
  format: yaml
  label: Angle Allowances API
  slug: angle-allowances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-allowances-api-openapi.yml
- filename: angle-angle-protocol-data-api-openapi.yml
  format: yaml
  label: Angle Protocol Data API
  slug: angle-angle-protocol-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-angle-protocol-data-api-openapi.yml
- filename: angle-app-api-openapi.yml
  format: yaml
  label: Angle App API
  slug: angle-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-app-api-openapi.yml
- filename: angle-apr-api-openapi.yml
  format: yaml
  label: Angle Apr API
  slug: angle-apr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-apr-api-openapi.yml
- filename: angle-balances-api-openapi.yml
  format: yaml
  label: Angle Balances API
  slug: angle-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-balances-api-openapi.yml
- filename: angle-borrow-api-openapi.yml
  format: yaml
  label: Angle Borrow API
  slug: angle-borrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-borrow-api-openapi.yml
- filename: angle-bridge-api-openapi.yml
  format: yaml
  label: Angle Bridge API
  slug: angle-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-bridge-api-openapi.yml
- filename: angle-dao-api-openapi.yml
  format: yaml
  label: Angle Dao API
  slug: angle-dao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-dao-api-openapi.yml
- filename: angle-helpers-api-openapi.yml
  format: yaml
  label: Angle Helpers API
  slug: angle-helpers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-helpers-api-openapi.yml
- filename: angle-incentives-api-openapi.yml
  format: yaml
  label: Angle Incentives API
  slug: angle-incentives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-incentives-api-openapi.yml
- filename: angle-integrators-api-openapi.yml
  format: yaml
  label: Angle Integrators API
  slug: angle-integrators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-integrators-api-openapi.yml
- filename: angle-perpetuals-api-openapi.yml
  format: yaml
  label: Angle Perpetuals API
  slug: angle-perpetuals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-perpetuals-api-openapi.yml
- filename: angle-pools-api-openapi.yml
  format: yaml
  label: Angle Pools API
  slug: angle-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-pools-api-openapi.yml
- filename: angle-prices-api-openapi.yml
  format: yaml
  label: Angle Prices API
  slug: angle-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-prices-api-openapi.yml
- filename: angle-savings-api-openapi.yml
  format: yaml
  label: Angle Savings API
  slug: angle-savings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-savings-api-openapi.yml
- filename: angle-tvl-api-openapi.yml
  format: yaml
  label: Angle Tvl API
  slug: angle-tvl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-tvl-api-openapi.yml
- filename: angle-user-related-information-api-openapi.yml
  format: yaml
  label: Angle User related information API
  slug: angle-user-related-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-user-related-information-api-openapi.yml
- filename: angle-vaultmanagers-api-openapi.yml
  format: yaml
  label: Angle VaultManagers API
  slug: angle-vaultmanagers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-vaultmanagers-api-openapi.yml
- filename: angle-vaults-api-openapi.yml
  format: yaml
  label: Angle Vaults API
  slug: angle-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-vaults-api-openapi.yml
- filename: angle-volume-api-openapi.yml
  format: yaml
  label: Angle Volume API
  slug: angle-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angle/openapi/angle-volume-api-openapi.yml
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
  domain: angle.money
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Feb  2 04:40:32 2027 GMT
  host: angle.money
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 04:40:32 2027 GMT
  host: api.angle.money
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api-staging.angle.money
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Angle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Angle, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Angle
provider_slug: angle
slug: angle-domain-security
source_filename: angle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: angle.money\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:40:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.angle.money\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:40:32 2027 GMT\n  hsts: null\n- host: api-staging.angle.money\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: angle.money\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n \
  \   published: false\n"
source_yaml_url: https://artifacts.apis.io/angle/security/angle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Stablecoins
- Decentralized Finance
- Blockchain
- Cryptocurrency
- Smart Contracts
- Ethereum
- SDK
---
