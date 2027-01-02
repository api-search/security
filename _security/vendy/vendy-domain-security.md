---
api_specs:
- filename: vendy-auth-api-openapi.yml
  format: yaml
  label: Vendy Auth API
  slug: vendy-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-auth-api-openapi.yml
- filename: vendy-bank-api-openapi.yml
  format: yaml
  label: Vendy Bank API
  slug: vendy-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-bank-api-openapi.yml
- filename: vendy-banks-api-openapi.yml
  format: yaml
  label: Vendy Banks API
  slug: vendy-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-banks-api-openapi.yml
- filename: vendy-dedicated-accounts-api-openapi.yml
  format: yaml
  label: Vendy Dedicated Accounts API
  slug: vendy-dedicated-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-dedicated-accounts-api-openapi.yml
- filename: vendy-payout-account-api-openapi.yml
  format: yaml
  label: Vendy Payout Account API
  slug: vendy-payout-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-payout-account-api-openapi.yml
- filename: vendy-payout-api-openapi.yml
  format: yaml
  label: Vendy Payout API
  slug: vendy-payout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-payout-api-openapi.yml
- filename: vendy-payouts-api-openapi.yml
  format: yaml
  label: Vendy Payouts API
  slug: vendy-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-payouts-api-openapi.yml
- filename: vendy-public-api-openapi.yml
  format: yaml
  label: Vendy Public API
  slug: vendy-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-public-api-openapi.yml
- filename: vendy-reversals-api-openapi.yml
  format: yaml
  label: Vendy Reversals API
  slug: vendy-reversals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-reversals-api-openapi.yml
- filename: vendy-subscription-api-openapi.yml
  format: yaml
  label: Vendy Subscription API
  slug: vendy-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-subscription-api-openapi.yml
- filename: vendy-transactions-api-openapi.yml
  format: yaml
  label: Vendy Transactions API
  slug: vendy-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-transactions-api-openapi.yml
- filename: vendy-transfers-api-openapi.yml
  format: yaml
  label: Vendy Transfers API
  slug: vendy-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-transfers-api-openapi.yml
- filename: vendy-wallet-transfers-api-openapi.yml
  format: yaml
  label: Vendy Wallet Transfers API
  slug: vendy-wallet-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-wallet-transfers-api-openapi.yml
- filename: vendy-wallets-api-openapi.yml
  format: yaml
  label: Vendy Wallets API
  slug: vendy-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-wallets-api-openapi.yml
- filename: vendy-webhooks-api-openapi.yml
  format: yaml
  label: Vendy Webhooks API
  slug: vendy-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: myvendy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar 14 04:24:16 2027 GMT
  host: myvendy.com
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
name: Vendy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vendy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vendy
provider_slug: vendy
slug: vendy-domain-security
source_filename: vendy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: myvendy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 04:24:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: myvendy.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vendy/security/vendy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Payments
- Social Commerce
- Conversational Commerce
- Agentic Payments
- Virtual Accounts
- Payouts
- Subscription
- Fintech
- Nigeria
---
