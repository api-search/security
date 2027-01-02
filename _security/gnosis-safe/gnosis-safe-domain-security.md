---
api_specs:
- filename: gnosis-safe-about-api-openapi.yml
  format: yaml
  label: Safe (Gnosis Safe) about API
  slug: gnosis-safe-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosis-safe/openapi/gnosis-safe-about-api-openapi.yml
- filename: gnosis-safe-analytics-api-openapi.yml
  format: yaml
  label: Safe (Gnosis Safe) analytics API
  slug: gnosis-safe-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosis-safe/openapi/gnosis-safe-analytics-api-openapi.yml
- filename: gnosis-safe-contracts-api-openapi.yml
  format: yaml
  label: Safe (Gnosis Safe) Contracts API
  slug: gnosis-safe-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosis-safe/openapi/gnosis-safe-contracts-api-openapi.yml
- filename: gnosis-safe-data-decoder-api-openapi.yml
  format: yaml
  label: Safe (Gnosis Safe) Data Decoder API
  slug: gnosis-safe-data-decoder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosis-safe/openapi/gnosis-safe-data-decoder-api-openapi.yml
- filename: gnosis-safe-delegates-api-openapi.yml
  format: yaml
  label: Safe (Gnosis Safe) Delegates API
  slug: gnosis-safe-delegates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosis-safe/openapi/gnosis-safe-delegates-api-openapi.yml
- filename: gnosis-safe-messages-api-openapi.yml
  format: yaml
  label: Safe (Gnosis Safe) Messages API
  slug: gnosis-safe-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosis-safe/openapi/gnosis-safe-messages-api-openapi.yml
- filename: gnosis-safe-modules-api-openapi.yml
  format: yaml
  label: Safe (Gnosis Safe) Modules API
  slug: gnosis-safe-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosis-safe/openapi/gnosis-safe-modules-api-openapi.yml
- filename: gnosis-safe-owners-api-openapi.yml
  format: yaml
  label: Safe (Gnosis Safe) Owners API
  slug: gnosis-safe-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosis-safe/openapi/gnosis-safe-owners-api-openapi.yml
- filename: gnosis-safe-safes-api-openapi.yml
  format: yaml
  label: Safe (Gnosis Safe) Safes API
  slug: gnosis-safe-safes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosis-safe/openapi/gnosis-safe-safes-api-openapi.yml
- filename: gnosis-safe-tokens-api-openapi.yml
  format: yaml
  label: Safe (Gnosis Safe) Tokens API
  slug: gnosis-safe-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosis-safe/openapi/gnosis-safe-tokens-api-openapi.yml
- filename: gnosis-safe-transactions-api-openapi.yml
  format: yaml
  label: Safe (Gnosis Safe) Transactions API
  slug: gnosis-safe-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosis-safe/openapi/gnosis-safe-transactions-api-openapi.yml
- filename: gnosis-safe-tx-service-api-openapi.yml
  format: yaml
  label: Safe (Gnosis Safe) Tx Service API
  slug: gnosis-safe-tx-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosis-safe/openapi/gnosis-safe-tx-service-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: safe.global
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - miro
  - openai
  - slack
hosts:
- cert_expires: May 27 12:14:41 2027 GMT
  host: safe.global
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 12:14:41 2027 GMT
  host: developer.safe.global
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 12:14:41 2027 GMT
  host: docs.safe.global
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
name: Safe (Gnosis Safe) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Safe (Gnosis Safe), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Safe (Gnosis Safe)
provider_slug: gnosis-safe
slug: gnosis-safe-domain-security
source_filename: gnosis-safe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: safe.global\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 12:14:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.safe.global\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 12:14:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.safe.global\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 12:14:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: safe.global\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - google\n  - miro\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gnosis-safe/security/gnosis-safe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Multisig
- Smart-contract
- Ethereum
- Web3
- Blockchain
- DeFi
- SAFe
- Gnosis
- Wallets
---
