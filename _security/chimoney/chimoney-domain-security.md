---
api_specs:
- filename: chimoney-account-api-openapi.yml
  format: yaml
  label: Chimoney Account API
  slug: chimoney-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-account-api-openapi.yml
- filename: chimoney-info-api-openapi.yml
  format: yaml
  label: Chimoney Info API
  slug: chimoney-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-info-api-openapi.yml
- filename: chimoney-interledger-api-openapi.yml
  format: yaml
  label: Chimoney Interledger API
  slug: chimoney-interledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-interledger-api-openapi.yml
- filename: chimoney-multicurrency-wallets-api-openapi.yml
  format: yaml
  label: Chimoney MultiCurrency Wallets API
  slug: chimoney-multicurrency-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-multicurrency-wallets-api-openapi.yml
- filename: chimoney-payments-api-openapi.yml
  format: yaml
  label: Chimoney Payments API
  slug: chimoney-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-payments-api-openapi.yml
- filename: chimoney-payouts-api-openapi.yml
  format: yaml
  label: Chimoney Payouts API
  slug: chimoney-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-payouts-api-openapi.yml
- filename: chimoney-redeem-api-openapi.yml
  format: yaml
  label: Chimoney Redeem API
  slug: chimoney-redeem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-redeem-api-openapi.yml
- filename: chimoney-wallet-api-openapi.yml
  format: yaml
  label: Chimoney Wallet API
  slug: chimoney-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-wallet-api-openapi.yml
- filename: chimoney-agents-api-openapi.yml
  format: yaml
  label: Chimoney Agents API
  slug: chimoney-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-agents-api-openapi.yml
- filename: chimoney-ai-api-openapi.yml
  format: yaml
  label: Chimoney AI API
  slug: chimoney-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-ai-api-openapi.yml
- filename: chimoney-beneficiary-api-openapi.yml
  format: yaml
  label: Chimoney Beneficiary API
  slug: chimoney-beneficiary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-beneficiary-api-openapi.yml
- filename: chimoney-pass-through-api-openapi.yml
  format: yaml
  label: Chimoney Pass Through API
  slug: chimoney-pass-through-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-pass-through-api-openapi.yml
- filename: chimoney-passport-api-openapi.yml
  format: yaml
  label: Chimoney Passport API
  slug: chimoney-passport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-passport-api-openapi.yml
- filename: chimoney-sub-account-api-openapi.yml
  format: yaml
  label: Chimoney Sub Account API
  slug: chimoney-sub-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-sub-account-api-openapi.yml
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
  domain: chimoney.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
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
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 28 19:18:55 2027 GMT
  host: chimoney.io
  hsts: false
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
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: chimoney.readme.io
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
- cert_expires: Feb 12 04:04:07 2027 GMT
  host: api.chimoney.io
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
name: Chimoney Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chimoney, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Chimoney
provider_slug: chimoney
slug: chimoney-domain-security
source_filename: chimoney-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chimoney.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:18:55 2027 GMT\n  hsts: false\n- host: chimoney.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.chimoney.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 04:04:07 2027 GMT\n  hsts: null\ndomains:\n- domain: chimoney.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chimoney/security/chimoney-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payouts
- Disbursements
- Payments
- Africa
- Global Payouts
- Wallets
- Multi-Currency
- Gift Cards
- Mobile Money
- Fintech
---
