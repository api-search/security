---
api_specs:
- filename: astrada-bank-accounts-api-openapi.yml
  format: yaml
  label: Astrada Bank Accounts API
  slug: astrada-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-bank-accounts-api-openapi.yml
- filename: astrada-bank-links-api-openapi.yml
  format: yaml
  label: Astrada Bank Links API
  slug: astrada-bank-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-bank-links-api-openapi.yml
- filename: astrada-bank-subscriptions-api-openapi.yml
  format: yaml
  label: Astrada Bank Subscriptions API
  slug: astrada-bank-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-bank-subscriptions-api-openapi.yml
- filename: astrada-bank-transactions-api-openapi.yml
  format: yaml
  label: Astrada Bank Transactions API
  slug: astrada-bank-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-bank-transactions-api-openapi.yml
- filename: astrada-bin-lookup-api-openapi.yml
  format: yaml
  label: Astrada Bin Lookup API
  slug: astrada-bin-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-bin-lookup-api-openapi.yml
- filename: astrada-card-api-openapi.yml
  format: yaml
  label: Astrada Card API
  slug: astrada-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-card-api-openapi.yml
- filename: astrada-card-subscription-api-openapi.yml
  format: yaml
  label: Astrada Card Subscription API
  slug: astrada-card-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-card-subscription-api-openapi.yml
- filename: astrada-card-verification-api-openapi.yml
  format: yaml
  label: Astrada Card Verification API
  slug: astrada-card-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-card-verification-api-openapi.yml
- filename: astrada-enrollment-methods-api-openapi.yml
  format: yaml
  label: Astrada Enrollment Methods API
  slug: astrada-enrollment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-enrollment-methods-api-openapi.yml
- filename: astrada-network-bulk-feeds-api-openapi.yml
  format: yaml
  label: Astrada Network Bulk Feeds API
  slug: astrada-network-bulk-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-network-bulk-feeds-api-openapi.yml
- filename: astrada-subaccounts-api-openapi.yml
  format: yaml
  label: Astrada Subaccounts API
  slug: astrada-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-subaccounts-api-openapi.yml
- filename: astrada-transaction-matches-api-openapi.yml
  format: yaml
  label: Astrada Transaction Matches API
  slug: astrada-transaction-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-transaction-matches-api-openapi.yml
- filename: astrada-transaction-messages-api-openapi.yml
  format: yaml
  label: Astrada Transaction Messages API
  slug: astrada-transaction-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-transaction-messages-api-openapi.yml
- filename: astrada-transactions-api-openapi.yml
  format: yaml
  label: Astrada Transactions API
  slug: astrada-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-transactions-api-openapi.yml
- filename: astrada-webhooks-api-openapi.yml
  format: yaml
  label: Astrada Webhooks API
  slug: astrada-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrada/openapi/astrada-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: astrada.co
  spf: true
hosts:
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: astrada.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  4 18:24:54 2027 GMT
  host: docs.astrada.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: api.astrada.co
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Astrada Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Astrada, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Astrada
provider_slug: astrada
slug: astrada-domain-security
source_filename: astrada-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: astrada.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.astrada.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:24:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.astrada.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: astrada.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/astrada/security/astrada-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Card Data
- Transaction Data
- Reconciliation
- Expense Management
- Data Infrastructure
---
