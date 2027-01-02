---
api_specs:
- filename: sui-coin-query-api-api-openapi.yml
  format: yaml
  label: Sui Coin Query API
  slug: sui-coin-query-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sui/openapi/sui-coin-query-api-api-openapi.yml
- filename: sui-extended-api-api-openapi.yml
  format: yaml
  label: Sui Extended API
  slug: sui-extended-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sui/openapi/sui-extended-api-api-openapi.yml
- filename: sui-governance-read-api-api-openapi.yml
  format: yaml
  label: Sui Governance Read API
  slug: sui-governance-read-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sui/openapi/sui-governance-read-api-api-openapi.yml
- filename: sui-move-utils-api-openapi.yml
  format: yaml
  label: Sui Move Utils API
  slug: sui-move-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sui/openapi/sui-move-utils-api-openapi.yml
- filename: sui-pubsub-api-openapi.yml
  format: yaml
  label: Sui PubSub API
  slug: sui-pubsub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sui/openapi/sui-pubsub-api-openapi.yml
- filename: sui-read-api-api-openapi.yml
  format: yaml
  label: Sui Read API
  slug: sui-read-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sui/openapi/sui-read-api-api-openapi.yml
- filename: sui-transaction-builder-api-api-openapi.yml
  format: yaml
  label: Sui Transaction Builder API
  slug: sui-transaction-builder-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sui/openapi/sui-transaction-builder-api-api-openapi.yml
- filename: sui-websocket-api-openapi.yml
  format: yaml
  label: Sui Websocket API
  slug: sui-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sui/openapi/sui-websocket-api-openapi.yml
- filename: sui-write-api-api-openapi.yml
  format: yaml
  label: Sui Write API
  slug: sui-write-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sui/openapi/sui-write-api-api-openapi.yml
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
  domain: sui.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mystenlabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Mar  8 03:34:04 2027 GMT
  host: sui.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 00:15:47 2027 GMT
  host: docs.sui.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: sui-mainnet.mystenlabs.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sui Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sui, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sui
provider_slug: sui
slug: sui-domain-security
source_filename: sui-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sui.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:34:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sui.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 00:15:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sui-mainnet.mystenlabs.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sui.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mystenlabs.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sui/security/sui-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- Move
- Web3
- Cryptocurrency
- Smart Contracts
- Sui
---
