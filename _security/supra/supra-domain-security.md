---
api_specs:
- filename: supra-accounts-api-openapi.yml
  format: yaml
  label: Supra Accounts API
  slug: supra-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supra/openapi/supra-accounts-api-openapi.yml
- filename: supra-block-api-openapi.yml
  format: yaml
  label: Supra Block API
  slug: supra-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supra/openapi/supra-block-api-openapi.yml
- filename: supra-consensus-api-openapi.yml
  format: yaml
  label: Supra Consensus API
  slug: supra-consensus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supra/openapi/supra-consensus-api-openapi.yml
- filename: supra-events-api-openapi.yml
  format: yaml
  label: Supra Events API
  slug: supra-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supra/openapi/supra-events-api-openapi.yml
- filename: supra-faucet-api-openapi.yml
  format: yaml
  label: Supra Faucet API
  slug: supra-faucet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supra/openapi/supra-faucet-api-openapi.yml
- filename: supra-proofs-api-openapi.yml
  format: yaml
  label: Supra Proofs API
  slug: supra-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supra/openapi/supra-proofs-api-openapi.yml
- filename: supra-tables-api-openapi.yml
  format: yaml
  label: Supra Tables API
  slug: supra-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supra/openapi/supra-tables-api-openapi.yml
- filename: supra-transactions-api-openapi.yml
  format: yaml
  label: Supra Transactions API
  slug: supra-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supra/openapi/supra-transactions-api-openapi.yml
- filename: supra-version-api-openapi.yml
  format: yaml
  label: Supra Version API
  slug: supra-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supra/openapi/supra-version-api-openapi.yml
- filename: supra-view-api-openapi.yml
  format: yaml
  label: Supra View API
  slug: supra-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supra/openapi/supra-view-api-openapi.yml
- filename: supra-websocket-api-openapi.yml
  format: yaml
  label: Supra Web Socket API
  slug: supra-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supra/openapi/supra-websocket-api-openapi.yml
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
  domain: supra.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Mar  8 05:39:50 2027 GMT
  host: supra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 09:07:06 2027 GMT
  host: docs.supra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 15:17:49 2027 GMT
  host: prod-kline-rest.supra.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Supra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Supra, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Supra
provider_slug: supra
slug: supra-domain-security
source_filename: supra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 05:39:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.supra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 09:07:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: prod-kline-rest.supra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:17:49 2027 GMT\n  hsts: null\ndomains:\n- domain: supra.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/supra/security/supra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- Layer 1
- Oracle
- Web3
- Market Data
- Smart Contracts
- Verifiable Randomness
- Cross-Chain Bridge
- Automation
- Move
- Cryptocurrency
- DeFi
---
