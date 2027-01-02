---
api_specs:
- filename: augustus-account-programs-api-openapi.yml
  format: yaml
  label: Augustus Account Programs API
  slug: augustus-account-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-account-programs-api-openapi.yml
- filename: augustus-accounts-api-openapi.yml
  format: yaml
  label: Augustus Accounts API
  slug: augustus-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-accounts-api-openapi.yml
- filename: augustus-api-key-api-openapi.yml
  format: yaml
  label: Augustus API Key API
  slug: augustus-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-api-key-api-openapi.yml
- filename: augustus-api-versions-api-openapi.yml
  format: yaml
  label: Augustus API Versions API
  slug: augustus-api-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-api-versions-api-openapi.yml
- filename: augustus-conversions-api-openapi.yml
  format: yaml
  label: Augustus Conversions API
  slug: augustus-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-conversions-api-openapi.yml
- filename: augustus-deposits-api-openapi.yml
  format: yaml
  label: Augustus Deposits API
  slug: augustus-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-deposits-api-openapi.yml
- filename: augustus-events-api-openapi.yml
  format: yaml
  label: Augustus Events API
  slug: augustus-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-events-api-openapi.yml
- filename: augustus-payouts-api-openapi.yml
  format: yaml
  label: Augustus Payouts API
  slug: augustus-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-payouts-api-openapi.yml
- filename: augustus-quotes-api-openapi.yml
  format: yaml
  label: Augustus Quotes API
  slug: augustus-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-quotes-api-openapi.yml
- filename: augustus-returns-api-openapi.yml
  format: yaml
  label: Augustus Returns API
  slug: augustus-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-returns-api-openapi.yml
- filename: augustus-scopes-api-openapi.yml
  format: yaml
  label: Augustus Scopes API
  slug: augustus-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-scopes-api-openapi.yml
- filename: augustus-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Augustus Webhook Deliveries API
  slug: augustus-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-webhook-deliveries-api-openapi.yml
- filename: augustus-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Augustus Webhook Subscriptions API
  slug: augustus-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-webhook-subscriptions-api-openapi.yml
- filename: augustus-webhook-events-api-openapi.yml
  format: yaml
  label: Augustus Webhook Events API
  slug: augustus-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-webhook-events-api-openapi.yml
- filename: augustus-account-holders-api-openapi.yml
  format: yaml
  label: Augustus Account Holders API
  slug: augustus-account-holders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-account-holders-api-openapi.yml
- filename: augustus-counterparties-api-openapi.yml
  format: yaml
  label: Augustus Counterparties API
  slug: augustus-counterparties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-counterparties-api-openapi.yml
- filename: augustus-payout-tracking-events-api-openapi.yml
  format: yaml
  label: Augustus Payout Tracking Events API
  slug: augustus-payout-tracking-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-payout-tracking-events-api-openapi.yml
- filename: augustus-simulations-api-openapi.yml
  format: yaml
  label: Augustus Simulations API
  slug: augustus-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-simulations-api-openapi.yml
- filename: augustus-transactions-api-openapi.yml
  format: yaml
  label: Augustus Transactions API
  slug: augustus-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-transactions-api-openapi.yml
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
  domain: augustus.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getivy.de
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Feb 10 08:34:31 2027 GMT
  host: augustus.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 10:16:14 2027 GMT
  host: docs.augustus.com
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
- cert_expires: Jun 20 12:12:24 2027 GMT
  host: api.getivy.de
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Augustus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Augustus, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Augustus
provider_slug: augustus
slug: augustus-domain-security
source_filename: augustus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: augustus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:34:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.augustus.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 10:16:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.getivy.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 12:12:24 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: augustus.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getivy.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/augustus/security/augustus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Payments
- Banking
- Open Banking
- Stablecoins
- Payouts
- Foreign Exchange
- Webhook
---
