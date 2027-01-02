---
api_specs:
- filename: utila-address-book-api-openapi.yml
  format: yaml
  label: Utila Address Book API
  slug: utila-address-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utila/openapi/utila-address-book-api-openapi.yml
- filename: utila-assets-api-openapi.yml
  format: yaml
  label: Utila Assets API
  slug: utila-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utila/openapi/utila-assets-api-openapi.yml
- filename: utila-balances-api-openapi.yml
  format: yaml
  label: Utila Balances API
  slug: utila-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utila/openapi/utila-balances-api-openapi.yml
- filename: utila-blockchains-api-openapi.yml
  format: yaml
  label: Utila Blockchains API
  slug: utila-blockchains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utila/openapi/utila-blockchains-api-openapi.yml
- filename: utila-transactions-api-openapi.yml
  format: yaml
  label: Utila Transactions API
  slug: utila-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utila/openapi/utila-transactions-api-openapi.yml
- filename: utila-vaults-api-openapi.yml
  format: yaml
  label: Utila Vaults API
  slug: utila-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utila/openapi/utila-vaults-api-openapi.yml
- filename: utila-wallets-api-openapi.yml
  format: yaml
  label: Utila Wallets API
  slug: utila-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utila/openapi/utila-wallets-api-openapi.yml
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
  domain: utila.io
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
  - google
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: utila.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 09:55:41 2027 GMT
  host: docs.utila.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 21 23:08:11 2027 GMT
  host: api.utila.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Utila Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Utila, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Utila
provider_slug: utila
slug: utila-domain-security
source_filename: utila-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: utila.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.utila.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 09:55:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.utila.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:08:11 2027 GMT\n  hsts: null\ndomains:\n- domain: utila.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/utila/security/utila-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Web3
- Digital Assets
- Stablecoins
- Custody
- MPC Wallets
- Blockchain
- Payments
- Treasury
---
