---
api_specs:
- filename: superform-auxiliary-api-openapi.yml
  format: yaml
  label: Superform Auxiliary API
  slug: superform-auxiliary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-auxiliary-api-openapi.yml
- filename: superform-balances-api-openapi.yml
  format: yaml
  label: Superform Balances API
  slug: superform-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-balances-api-openapi.yml
- filename: superform-contract-checker-api-openapi.yml
  format: yaml
  label: Superform Contract Checker API
  slug: superform-contract-checker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-contract-checker-api-openapi.yml
- filename: superform-data-api-openapi.yml
  format: yaml
  label: Superform Data API
  slug: superform-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-data-api-openapi.yml
- filename: superform-execution-api-openapi.yml
  format: yaml
  label: Superform Execution API
  slug: superform-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-execution-api-openapi.yml
- filename: superform-explorer-api-openapi.yml
  format: yaml
  label: Superform Explorer API
  slug: superform-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-explorer-api-openapi.yml
- filename: superform-health-api-openapi.yml
  format: yaml
  label: Superform Health API
  slug: superform-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-health-api-openapi.yml
- filename: superform-migrate-api-openapi.yml
  format: yaml
  label: Superform Migrate API
  slug: superform-migrate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-migrate-api-openapi.yml
- filename: superform-protocol-api-openapi.yml
  format: yaml
  label: Superform Protocol API
  slug: superform-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-protocol-api-openapi.yml
- filename: superform-protocol-rewards-api-openapi.yml
  format: yaml
  label: Superform Protocol Rewards API
  slug: superform-protocol-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-protocol-rewards-api-openapi.yml
- filename: superform-simulator-api-openapi.yml
  format: yaml
  label: Superform Simulator API
  slug: superform-simulator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-simulator-api-openapi.yml
- filename: superform-stats-api-openapi.yml
  format: yaml
  label: Superform Stats API
  slug: superform-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-stats-api-openapi.yml
- filename: superform-superrewardsapi-api-openapi.yml
  format: yaml
  label: Superform SuperRewardsAPI API
  slug: superform-superrewardsapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-superrewardsapi-api-openapi.yml
- filename: superform-token-distribution-api-openapi.yml
  format: yaml
  label: Superform Token Distribution API
  slug: superform-token-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-token-distribution-api-openapi.yml
- filename: superform-vault-api-openapi.yml
  format: yaml
  label: Superform Vault API
  slug: superform-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superform/openapi/superform-vault-api-openapi.yml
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
  domain: superform.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - notion
hosts:
- cert_expires: Feb 13 18:23:09 2027 GMT
  host: superform.xyz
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
- cert_expires: Feb 19 18:00:29 2027 GMT
  host: docs.superform.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 03:14:34 2027 GMT
  host: api.superform.xyz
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
name: Superform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superform, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Superform
provider_slug: superform
slug: superform-domain-security
source_filename: superform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: superform.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:23:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.superform.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 18:00:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.superform.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 03:14:34 2027 GMT\n  hsts: null\ndomains:\n- domain: superform.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - notion\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superform/security/superform-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Defi Yield
- DeFi
- Vault
- Yield Aggregation
- Cross-Chain
- Onchain
- Blockchain
- Smart Accounts
---
