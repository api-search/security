---
api_specs:
- filename: boost-action-api-openapi.yml
  format: yaml
  label: Boost Action API
  slug: boost-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boost/openapi/boost-action-api-openapi.yml
- filename: boost-action-template-api-openapi.yml
  format: yaml
  label: Boost Action Template API
  slug: boost-action-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boost/openapi/boost-action-template-api-openapi.yml
- filename: boost-blocklist-api-openapi.yml
  format: yaml
  label: Boost Blocklist API
  slug: boost-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boost/openapi/boost-blocklist-api-openapi.yml
- filename: boost-boost-api-openapi.yml
  format: yaml
  label: Boost API
  slug: boost-boost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boost/openapi/boost-boost-api-openapi.yml
- filename: boost-budget-api-openapi.yml
  format: yaml
  label: Boost Budget API
  slug: boost-budget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boost/openapi/boost-budget-api-openapi.yml
- filename: boost-contract-api-openapi.yml
  format: yaml
  label: Boost Contract API
  slug: boost-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boost/openapi/boost-contract-api-openapi.yml
- filename: boost-rewardkit-api-openapi.yml
  format: yaml
  label: Boost RewardKit API
  slug: boost-rewardkit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boost/openapi/boost-rewardkit-api-openapi.yml
- filename: boost-rewardkittrending-api-openapi.yml
  format: yaml
  label: Boost RewardKitTrending API
  slug: boost-rewardkittrending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boost/openapi/boost-rewardkittrending-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: boost.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 11:39:53 2027 GMT
  host: boost.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 16:05:15 2027 GMT
  host: docs.boost.xyz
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
- cert_expires: Feb 14 16:05:15 2027 GMT
  host: api-v2.boost.xyz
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Boost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boost, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Boost
provider_slug: boost
slug: boost-domain-security
source_filename: boost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boost.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 11:39:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.boost.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:05:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-v2.boost.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:05:15 2027 GMT\n  hsts: null\ndomains:\n- domain: boost.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boost/security/boost-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Web3
- Incentives
- Rewards
- Blockchain
- DeFi
- Onchain
- EVM
- Loyalty & Incentives
---
