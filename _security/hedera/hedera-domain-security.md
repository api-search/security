---
api_specs:
- filename: hedera-accounts-api-openapi.yml
  format: yaml
  label: Hedera Accounts API
  slug: hedera-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedera/openapi/hedera-accounts-api-openapi.yml
- filename: hedera-airdrops-api-openapi.yml
  format: yaml
  label: Hedera Airdrops API
  slug: hedera-airdrops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedera/openapi/hedera-airdrops-api-openapi.yml
- filename: hedera-balances-api-openapi.yml
  format: yaml
  label: Hedera Balances API
  slug: hedera-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedera/openapi/hedera-balances-api-openapi.yml
- filename: hedera-blocks-api-openapi.yml
  format: yaml
  label: Hedera Blocks API
  slug: hedera-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedera/openapi/hedera-blocks-api-openapi.yml
- filename: hedera-contracts-api-openapi.yml
  format: yaml
  label: Hedera Contracts API
  slug: hedera-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedera/openapi/hedera-contracts-api-openapi.yml
- filename: hedera-network-api-openapi.yml
  format: yaml
  label: Hedera Network API
  slug: hedera-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedera/openapi/hedera-network-api-openapi.yml
- filename: hedera-schedules-api-openapi.yml
  format: yaml
  label: Hedera Schedules API
  slug: hedera-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedera/openapi/hedera-schedules-api-openapi.yml
- filename: hedera-tokens-api-openapi.yml
  format: yaml
  label: Hedera Tokens API
  slug: hedera-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedera/openapi/hedera-tokens-api-openapi.yml
- filename: hedera-topics-api-openapi.yml
  format: yaml
  label: Hedera Topics API
  slug: hedera-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedera/openapi/hedera-topics-api-openapi.yml
- filename: hedera-transactions-api-openapi.yml
  format: yaml
  label: Hedera Transactions API
  slug: hedera-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedera/openapi/hedera-transactions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hedera.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - notion
hosts:
- cert_expires: Mar  8 08:15:21 2027 GMT
  host: www.hedera.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 07:33:05 2027 GMT
  host: portal.hedera.com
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
- cert_expires: Feb  1 06:10:08 2027 GMT
  host: docs.hedera.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hedera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hedera, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hedera
provider_slug: hedera
slug: hedera-domain-security
source_filename: hedera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hedera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 08:15:21 2027 GMT\n  hsts: false\n- host: portal.hedera.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 07:33:05 2027 GMT\n  hsts: null\n- host: docs.hedera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 06:10:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hedera.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hedera/security/hedera-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hedera
- Distributed Ledger
- Blockchain
- DLT
- Hashgraph
- Transaction
- Tokens
- NFT
- Smart Contracts
- Enterprise
---
