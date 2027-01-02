---
api_specs:
- filename: iota-auth-api-openapi.yml
  format: yaml
  label: IOTA Auth API
  slug: iota-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-auth-api-openapi.yml
- filename: iota-chains-api-openapi.yml
  format: yaml
  label: IOTA Chains API
  slug: iota-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-chains-api-openapi.yml
- filename: iota-coin-query-api-openapi.yml
  format: yaml
  label: IOTA Coin Query API
  slug: iota-coin-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-coin-query-api-openapi.yml
- filename: iota-corecontracts-api-openapi.yml
  format: yaml
  label: IOTA Corecontracts API
  slug: iota-corecontracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-corecontracts-api-openapi.yml
- filename: iota-extended-api-openapi.yml
  format: yaml
  label: IOTA Extended API
  slug: iota-extended-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-extended-api-openapi.yml
- filename: iota-governance-api-openapi.yml
  format: yaml
  label: IOTA Governance API
  slug: iota-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-governance-api-openapi.yml
- filename: iota-health-api-openapi.yml
  format: yaml
  label: IOTA Health API
  slug: iota-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-health-api-openapi.yml
- filename: iota-metrics-api-openapi.yml
  format: yaml
  label: IOTA Metrics API
  slug: iota-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-metrics-api-openapi.yml
- filename: iota-move-utils-api-openapi.yml
  format: yaml
  label: IOTA Move Utils API
  slug: iota-move-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-move-utils-api-openapi.yml
- filename: iota-node-api-openapi.yml
  format: yaml
  label: IOTA Node API
  slug: iota-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-node-api-openapi.yml
- filename: iota-read-api-openapi.yml
  format: yaml
  label: IOTA Read API
  slug: iota-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-read-api-openapi.yml
- filename: iota-requests-api-openapi.yml
  format: yaml
  label: IOTA Requests API
  slug: iota-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-requests-api-openapi.yml
- filename: iota-transaction-builder-api-openapi.yml
  format: yaml
  label: IOTA Transaction Builder API
  slug: iota-transaction-builder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-transaction-builder-api-openapi.yml
- filename: iota-users-api-openapi.yml
  format: yaml
  label: IOTA Users API
  slug: iota-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-users-api-openapi.yml
- filename: iota-write-api-openapi.yml
  format: yaml
  label: IOTA Write API
  slug: iota-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-write-api-openapi.yml
- filename: iota-ws-api-openapi.yml
  format: yaml
  label: IOTA Ws API
  slug: iota-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-ws-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: iota.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - github
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: iota.cafe
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 05:17:36 2027 GMT
  host: www.iota.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 13 05:17:36 2027 GMT
  host: docs.iota.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Dec 31 06:43:05 2026 GMT
  host: graphql.mainnet.iota.cafe
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: IOTA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IOTA, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: IOTA
provider_slug: iota
slug: iota-domain-security
source_filename: iota-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iota.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 05:17:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.iota.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 05:17:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: graphql.mainnet.iota.cafe\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 06:43:05 2026 GMT\n  hsts: false\ndomains:\n- domain: iota.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - github\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: iota.cafe\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iota/security/iota-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Distributed Ledger
- Web3
- DeFi
- Cryptocurrency
- Move
- Tangle
---
