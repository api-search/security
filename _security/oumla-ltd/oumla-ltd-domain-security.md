---
api_specs:
- filename: oumla-ltd-addresses-api-openapi.yml
  format: yaml
  label: Oumla Ltd Addresses API
  slug: oumla-ltd-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oumla-ltd/openapi/oumla-ltd-addresses-api-openapi.yml
- filename: oumla-ltd-assets-api-openapi.yml
  format: yaml
  label: Oumla Ltd Assets API
  slug: oumla-ltd-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oumla-ltd/openapi/oumla-ltd-assets-api-openapi.yml
- filename: oumla-ltd-contract-interactions-api-openapi.yml
  format: yaml
  label: Oumla Ltd Contract Interactions API
  slug: oumla-ltd-contract-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oumla-ltd/openapi/oumla-ltd-contract-interactions-api-openapi.yml
- filename: oumla-ltd-contract-templates-api-openapi.yml
  format: yaml
  label: Oumla Ltd Contract Templates API
  slug: oumla-ltd-contract-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oumla-ltd/openapi/oumla-ltd-contract-templates-api-openapi.yml
- filename: oumla-ltd-deployed-contracts-api-openapi.yml
  format: yaml
  label: Oumla Ltd Deployed Contracts API
  slug: oumla-ltd-deployed-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oumla-ltd/openapi/oumla-ltd-deployed-contracts-api-openapi.yml
- filename: oumla-ltd-networks-api-openapi.yml
  format: yaml
  label: Oumla Ltd Networks API
  slug: oumla-ltd-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oumla-ltd/openapi/oumla-ltd-networks-api-openapi.yml
- filename: oumla-ltd-profiles-api-openapi.yml
  format: yaml
  label: Oumla Ltd Profiles API
  slug: oumla-ltd-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oumla-ltd/openapi/oumla-ltd-profiles-api-openapi.yml
- filename: oumla-ltd-tokenization-api-openapi.yml
  format: yaml
  label: Oumla Ltd Tokenization API
  slug: oumla-ltd-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oumla-ltd/openapi/oumla-ltd-tokenization-api-openapi.yml
- filename: oumla-ltd-transactions-api-openapi.yml
  format: yaml
  label: Oumla Ltd Transactions API
  slug: oumla-ltd-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oumla-ltd/openapi/oumla-ltd-transactions-api-openapi.yml
- filename: oumla-ltd-wallets-api-openapi.yml
  format: yaml
  label: Oumla Ltd Wallets API
  slug: oumla-ltd-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oumla-ltd/openapi/oumla-ltd-wallets-api-openapi.yml
- filename: oumla-ltd-withdraw-api-openapi.yml
  format: yaml
  label: Oumla Ltd Withdraw API
  slug: oumla-ltd-withdraw-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oumla-ltd/openapi/oumla-ltd-withdraw-api-openapi.yml
- filename: oumla-ltd-workflows-api-openapi.yml
  format: yaml
  label: Oumla Ltd Workflows API
  slug: oumla-ltd-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oumla-ltd/openapi/oumla-ltd-workflows-api-openapi.yml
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
  domain: oumla.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
  - slack
hosts:
- cert_expires: Jan 15 08:33:04 2027 GMT
  host: oumla.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 04:36:40 2027 GMT
  host: docs.oumla.com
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
- cert_expires: Feb 14 06:07:45 2027 GMT
  host: sandbox.oumla.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Oumla Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oumla, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Oumla
provider_slug: oumla-ltd
slug: oumla-ltd-domain-security
source_filename: oumla-ltd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oumla.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 08:33:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.oumla.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 04:36:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sandbox.oumla.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:07:45 2027 GMT\n  hsts: null\ndomains:\n- domain: oumla.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  - slack\n  mx:\
  \ 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oumla-ltd/security/oumla-ltd-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Blockchain
- Digital Assets
- Wallet Infrastructure
- Custody
- Tokenization
- Smart Contracts
- Web3
- Fintech
- Saudi Arabia
---
