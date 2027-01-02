---
api_specs:
- filename: fin-authentication-api-openapi.yml
  format: yaml
  label: Fin.com Authentication API (Orchestration)
  slug: fin-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-authentication-api-openapi.yml
- filename: fin-balances-api-openapi.yml
  format: yaml
  label: Fin.com Balances API (Orchestration)
  slug: fin-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-balances-api-openapi.yml
- filename: fin-beneficiaries-api-openapi.yml
  format: yaml
  label: Fin.com Beneficiaries API (v4)
  slug: fin-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-beneficiaries-api-openapi.yml
- filename: fin-catalogue-api-openapi.yml
  format: yaml
  label: Fin.com Catalogue API (Orchestration)
  slug: fin-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-catalogue-api-openapi.yml
- filename: fin-customers-api-openapi.yml
  format: yaml
  label: Fin.com Customers API (v4)
  slug: fin-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-customers-api-openapi.yml
- filename: fin-transactions-api-openapi.yml
  format: yaml
  label: Fin.com Transactions API (Orchestration)
  slug: fin-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-transactions-api-openapi.yml
- filename: fin-virtual-accounts-api-openapi.yml
  format: yaml
  label: Fin.com Virtual Accounts API (Orchestration)
  slug: fin-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-virtual-accounts-api-openapi.yml
- filename: fin-webhooks-api-openapi.yml
  format: yaml
  label: Fin.com Webhooks API (Orchestration)
  slug: fin-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-webhooks-api-openapi.yml
- filename: fin-accounts-api-openapi.yml
  format: yaml
  label: Fin.com Accounts API (v4)
  slug: fin-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-accounts-api-openapi.yml
- filename: fin-audit-log-api-openapi.yml
  format: yaml
  label: Fin.com Audit log API (v4)
  slug: fin-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-audit-log-api-openapi.yml
- filename: fin-crypto-orchestration-api-openapi.yml
  format: yaml
  label: Fin.com Crypto Orchestration API
  slug: fin-crypto-orchestration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-crypto-orchestration-api-openapi.yml
- filename: fin-events-api-openapi.yml
  format: yaml
  label: Fin.com Events API (v4)
  slug: fin-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-events-api-openapi.yml
- filename: fin-fees-fx-rates-api-openapi.yml
  format: yaml
  label: Fin.com Fees & FX Rates API (Orchestration)
  slug: fin-fees-fx-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-fees-fx-rates-api-openapi.yml
- filename: fin-funding-wallets-and-withdrawals-api-openapi.yml
  format: yaml
  label: Fin.com Funding wallets and withdrawals API (v4)
  slug: fin-funding-wallets-and-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-funding-wallets-and-withdrawals-api-openapi.yml
- filename: fin-organisation-api-openapi.yml
  format: yaml
  label: Fin.com Organisation API (v4)
  slug: fin-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-organisation-api-openapi.yml
- filename: fin-requests-for-information-api-openapi.yml
  format: yaml
  label: Fin.com Requests for information API (v4)
  slug: fin-requests-for-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-requests-for-information-api-openapi.yml
- filename: fin-sandbox-money-api-openapi.yml
  format: yaml
  label: Fin.com Sandbox money API (v4)
  slug: fin-sandbox-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-sandbox-money-api-openapi.yml
- filename: fin-transfers-api-openapi.yml
  format: yaml
  label: Fin.com Transfers API (v4)
  slug: fin-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-transfers-api-openapi.yml
- filename: fin-usdc-wallets-and-balances-api-openapi.yml
  format: yaml
  label: Fin.com USDC wallets and balances API (v4)
  slug: fin-usdc-wallets-and-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-usdc-wallets-and-balances-api-openapi.yml
- filename: fin-verification-api-openapi.yml
  format: yaml
  label: Fin.com Verification API (v4)
  slug: fin-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-verification-api-openapi.yml
- filename: fin-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Fin.com Webhook endpoints API (v4)
  slug: fin-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-webhook-endpoints-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2027-01-01'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fin.com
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
  - slack
  - twilio
hosts:
- cert_expires: Mar 28 18:01:07 2027 GMT
  host: www.fin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 01:25:31 2027 GMT
  host: developer.fin.com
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
- cert_expires: Mar 28 06:10:26 2027 GMT
  host: api.fin.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fin.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fin.com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fin.com
provider_slug: fin
slug: fin-domain-security
source_filename: fin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2027-01-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 18:01:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.fin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:25:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.fin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 06:10:26 2027 GMT\n  hsts: null\ndomains:\n- domain: fin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n\
  \  - atlassian\n  - google\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2027-01-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fin/security/fin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Cross-Border Payments
- Stablecoins
- Fintech
- Money Movement
- Foreign Exchange
- Virtual Accounts
- Cryptocurrency
---
