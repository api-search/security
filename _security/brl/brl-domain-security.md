---
api_specs:
- filename: brl-accounts-api-openapi.yml
  format: yaml
  label: BRL Accounts API
  slug: brl-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-accounts-api-openapi.yml
- filename: brl-assets-api-openapi.yml
  format: yaml
  label: BRL Assets API
  slug: brl-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-assets-api-openapi.yml
- filename: brl-claims-api-openapi.yml
  format: yaml
  label: BRL Claims API
  slug: brl-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-claims-api-openapi.yml
- filename: brl-nft-transfers-api-openapi.yml
  format: yaml
  label: BRL Nft Transfers API
  slug: brl-nft-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-nft-transfers-api-openapi.yml
- filename: brl-orders-api-openapi.yml
  format: yaml
  label: BRL Orders API
  slug: brl-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-orders-api-openapi.yml
- filename: brl-quotes-api-openapi.yml
  format: yaml
  label: BRL Quotes API
  slug: brl-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-quotes-api-openapi.yml
- filename: brl-tax-exemption-api-openapi.yml
  format: yaml
  label: BRL Tax Exemption API
  slug: brl-tax-exemption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-tax-exemption-api-openapi.yml
- filename: brl-transfers-api-openapi.yml
  format: yaml
  label: BRL Transfers API
  slug: brl-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-transfers-api-openapi.yml
- filename: brl-wallets-api-openapi.yml
  format: yaml
  label: BRL Wallets API
  slug: brl-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-wallets-api-openapi.yml
- filename: brl-withdrawals-api-openapi.yml
  format: yaml
  label: BRL Withdrawals API
  slug: brl-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-withdrawals-api-openapi.yml
- filename: brl-crown-api-webhooks-api-openapi.yml
  format: yaml
  label: BRL Crown API & Webhooks API
  slug: brl-crown-api-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-crown-api-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brl.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crown-brlv.com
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
  - hubspot
  - microsoft
  - notion
hosts:
- cert_expires: Jan 20 07:42:42 2027 GMT
  host: brl.xyz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:29:05 2027 GMT
  host: docs.crown-brlv.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: app.crown-brlv.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BRL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BRL, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: BRL
provider_slug: brl
slug: brl-domain-security
source_filename: brl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: brl.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 07:42:42 2027 GMT\n  hsts: false\n- host: docs.crown-brlv.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:29:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.crown-brlv.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: brl.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: crown-brlv.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brl/security/brl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Stablecoins
- Payments
- Brazil
- Pix
- Fintech
- Blockchain
- Digital Assets
- Wallets
- Yield
- Stablecoin Issuance
---
