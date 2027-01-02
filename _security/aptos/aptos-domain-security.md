---
api_specs:
- filename: aptos-accounts-api-openapi.yml
  format: yaml
  label: Aptos Accounts API
  slug: aptos-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-accounts-api-openapi.yml
- filename: aptos-blocks-api-openapi.yml
  format: yaml
  label: Aptos Blocks API
  slug: aptos-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-blocks-api-openapi.yml
- filename: aptos-events-api-openapi.yml
  format: yaml
  label: Aptos Events API
  slug: aptos-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-events-api-openapi.yml
- filename: aptos-general-api-openapi.yml
  format: yaml
  label: Aptos General API
  slug: aptos-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-general-api-openapi.yml
- filename: aptos-tables-api-openapi.yml
  format: yaml
  label: Aptos Tables API
  slug: aptos-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-tables-api-openapi.yml
- filename: aptos-transactions-api-openapi.yml
  format: yaml
  label: Aptos Transactions API
  slug: aptos-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-transactions-api-openapi.yml
- filename: aptos-view-api-openapi.yml
  format: yaml
  label: Aptos View API
  slug: aptos-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-view-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: aptos.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: aptoslabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Feb  9 06:30:33 2027 GMT
  host: aptos.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 00:23:24 2027 GMT
  host: api.mainnet.aptoslabs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 00:23:24 2027 GMT
  host: grpc.mainnet.aptoslabs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aptos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aptos, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Aptos
provider_slug: aptos
slug: aptos-domain-security
source_filename: aptos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aptos.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 06:30:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.mainnet.aptoslabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 00:23:24 2027 GMT\n  hsts: null\n- host: grpc.mainnet.aptoslabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 00:23:24 2027 GMT\n  hsts: null\ndomains:\n- domain: aptos.dev\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: aptoslabs.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n\
  \  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aptos/security/aptos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Web3
- Move
- Layer 1
- Cryptocurrency
- NFT
- Smart Contracts
- DeFi
- Transaction
- Account
- GraphQL
- gRPC
---
