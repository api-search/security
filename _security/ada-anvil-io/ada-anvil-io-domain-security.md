---
api_specs:
- filename: ada-anvil-io-analytics-api-openapi.yml
  format: yaml
  label: Anvil Analytics API
  slug: ada-anvil-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-analytics-api-openapi.yml
- filename: ada-anvil-io-blueprints-api-openapi.yml
  format: yaml
  label: Anvil Blueprints API
  slug: ada-anvil-io-blueprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-blueprints-api-openapi.yml
- filename: ada-anvil-io-marketplace-api-openapi.yml
  format: yaml
  label: Anvil Marketplace API
  slug: ada-anvil-io-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-marketplace-api-openapi.yml
- filename: ada-anvil-io-otc-api-openapi.yml
  format: yaml
  label: Anvil OTC API
  slug: ada-anvil-io-otc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-otc-api-openapi.yml
- filename: ada-anvil-io-schemas-api-openapi.yml
  format: yaml
  label: Anvil Schemas API
  slug: ada-anvil-io-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-schemas-api-openapi.yml
- filename: ada-anvil-io-tournaments-api-openapi.yml
  format: yaml
  label: Anvil Tournaments API
  slug: ada-anvil-io-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-tournaments-api-openapi.yml
- filename: ada-anvil-io-transactions-api-openapi.yml
  format: yaml
  label: Anvil Transactions API
  slug: ada-anvil-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-transactions-api-openapi.yml
- filename: ada-anvil-io-utils-api-openapi.yml
  format: yaml
  label: Anvil Utils API
  slug: ada-anvil-io-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-utils-api-openapi.yml
- filename: ada-anvil-io-validators-api-openapi.yml
  format: yaml
  label: Anvil Validators API
  slug: ada-anvil-io-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-validators-api-openapi.yml
- filename: ada-anvil-io-vestings-api-openapi.yml
  format: yaml
  label: Anvil Vestings API
  slug: ada-anvil-io-vestings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-vestings-api-openapi.yml
- filename: ada-anvil-io-wallets-api-openapi.yml
  format: yaml
  label: Anvil Wallets API
  slug: ada-anvil-io-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-wallets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ada-anvil.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 09:57:30 2027 GMT
  host: ada-anvil.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Anvil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anvil, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Anvil
provider_slug: ada-anvil-io
slug: ada-anvil-io-domain-security
source_filename: ada-anvil-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ada-anvil.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 09:57:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ada-anvil.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ada-anvil-io/security/ada-anvil-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Blockchain
- Cardano
- Web3
- NFT
- Smart Contracts
- Transactions
- Wallets
---
