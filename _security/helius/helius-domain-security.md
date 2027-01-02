---
api_specs:
- filename: helius-asyncapi.yml
  format: yaml
  label: Helius Solana RPC
  slug: rpc
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/helius/asyncapi/helius-asyncapi.yml
- filename: helius-addresses-api-openapi.yml
  format: yaml
  label: Helius Addresses API
  slug: helius-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-addresses-api-openapi.yml
- filename: helius-admin-api-openapi.yml
  format: yaml
  label: Helius Admin API
  slug: helius-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-admin-api-openapi.yml
- filename: helius-balances-api-openapi.yml
  format: yaml
  label: Helius Balances API
  slug: helius-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-balances-api-openapi.yml
- filename: helius-funding-api-openapi.yml
  format: yaml
  label: Helius Funding API
  slug: helius-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-funding-api-openapi.yml
- filename: helius-helius-api-catalog-api-openapi.yml
  format: yaml
  label: Helius API Catalog API
  slug: helius-helius-api-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-helius-api-catalog-api-openapi.yml
- filename: helius-history-api-openapi.yml
  format: yaml
  label: Helius History API
  slug: helius-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-history-api-openapi.yml
- filename: helius-identity-api-openapi.yml
  format: yaml
  label: Helius Identity API
  slug: helius-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-identity-api-openapi.yml
- filename: helius-sender-api-openapi.yml
  format: yaml
  label: Helius Sender API
  slug: helius-sender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-sender-api-openapi.yml
- filename: helius-tokens-api-openapi.yml
  format: yaml
  label: Helius Tokens API
  slug: helius-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-tokens-api-openapi.yml
- filename: helius-transactions-api-openapi.yml
  format: yaml
  label: Helius Transactions API
  slug: helius-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-transactions-api-openapi.yml
- filename: helius-transfers-api-openapi.yml
  format: yaml
  label: Helius Transfers API
  slug: helius-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-transfers-api-openapi.yml
- filename: helius-webhooks-api-openapi.yml
  format: yaml
  label: Helius Webhooks API
  slug: helius-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-webhooks-api-openapi.yml
- filename: helius-nfts-api-openapi.yml
  format: yaml
  label: Helius NF Ts API
  slug: helius-nfts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helius/openapi/helius-nfts-api-openapi.yml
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
  domain: helius.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: helius.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar  7 14:27:50 2027 GMT
  host: www.helius.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 17:48:07 2027 GMT
  host: api.helius.xyz
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 08:16:12 2027 GMT
  host: laserstream-mainnet.helius-rpc.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Helius Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Helius, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Helius
provider_slug: helius
slug: helius-domain-security
source_filename: helius-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.helius.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 14:27:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.helius.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 17:48:07 2027 GMT\n  hsts: null\n- host: laserstream-mainnet.helius-rpc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 08:16:12 2027 GMT\n  hsts: null\ndomains:\n- domain: helius.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: helius.xyz\n  dnssec: true\n\
  \  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - openai\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/helius/security/helius-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Web3
- Blockchain
- Solana
- RPC
- DAS
- Streams
- Real-Time
- A2A
---
