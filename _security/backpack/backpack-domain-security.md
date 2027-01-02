---
api_specs:
- filename: backpack-account-api-openapi.yml
  format: yaml
  label: Backpack Account API
  slug: backpack-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-account-api-openapi.yml
- filename: backpack-assets-api-openapi.yml
  format: yaml
  label: Backpack Assets API
  slug: backpack-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-assets-api-openapi.yml
- filename: backpack-borrow-lend-api-openapi.yml
  format: yaml
  label: Backpack Borrow Lend API
  slug: backpack-borrow-lend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-borrow-lend-api-openapi.yml
- filename: backpack-borrow-lend-markets-api-openapi.yml
  format: yaml
  label: Backpack Borrow Lend Markets API
  slug: backpack-borrow-lend-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-borrow-lend-markets-api-openapi.yml
- filename: backpack-capital-api-openapi.yml
  format: yaml
  label: Backpack Capital API
  slug: backpack-capital-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-capital-api-openapi.yml
- filename: backpack-markets-api-openapi.yml
  format: yaml
  label: Backpack Markets API
  slug: backpack-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-markets-api-openapi.yml
- filename: backpack-order-api-openapi.yml
  format: yaml
  label: Backpack Order API
  slug: backpack-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-order-api-openapi.yml
- filename: backpack-position-api-openapi.yml
  format: yaml
  label: Backpack Position API
  slug: backpack-position-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-position-api-openapi.yml
- filename: backpack-rfq-api-openapi.yml
  format: yaml
  label: Backpack RFQ API
  slug: backpack-rfq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-rfq-api-openapi.yml
- filename: backpack-strategy-api-openapi.yml
  format: yaml
  label: Backpack Strategy API
  slug: backpack-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-strategy-api-openapi.yml
- filename: backpack-system-api-openapi.yml
  format: yaml
  label: Backpack System API
  slug: backpack-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-system-api-openapi.yml
- filename: backpack-trades-api-openapi.yml
  format: yaml
  label: Backpack Trades API
  slug: backpack-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-trades-api-openapi.yml
- filename: backpack-vaults-api-openapi.yml
  format: yaml
  label: Backpack Vaults API
  slug: backpack-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-vaults-api-openapi.yml
- filename: backpack-withdrawal-delays-api-openapi.yml
  format: yaml
  label: Backpack Withdrawal Delays API
  slug: backpack-withdrawal-delays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpack/openapi/backpack-withdrawal-delays-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: backpack.exchange
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: backpack.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: www.backpack.exchange
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 16:42:03 2027 GMT
  host: backpack.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 12 23:59:59 2027 GMT
  host: backpack.exchange
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Backpack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Backpack, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Backpack
provider_slug: backpack
slug: backpack-domain-security
source_filename: backpack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.backpack.exchange\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: backpack.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:42:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: backpack.exchange\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: backpack.exchange\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: backpack.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/backpack/security/backpack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Exchange
- Wallets
- Trading
- Perpetuals
- Solana
- Web3
- DeFi
- xNFT
- Anchor
- Coral
- Centralized Exchange
- Self-Custody
- Real-Time
---
