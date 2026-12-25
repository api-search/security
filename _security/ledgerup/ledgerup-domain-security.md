---
api_specs:
- filename: ledgerup-accounts-api-openapi.yml
  format: yaml
  label: LedgerUp Accounts API
  slug: ledgerup-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-accounts-api-openapi.yml
- filename: ledgerup-contracts-api-openapi.yml
  format: yaml
  label: LedgerUp Contracts API
  slug: ledgerup-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-contracts-api-openapi.yml
- filename: ledgerup-currencies-api-openapi.yml
  format: yaml
  label: LedgerUp Currencies API
  slug: ledgerup-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-currencies-api-openapi.yml
- filename: ledgerup-customers-api-openapi.yml
  format: yaml
  label: LedgerUp Customers API
  slug: ledgerup-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-customers-api-openapi.yml
- filename: ledgerup-events-api-openapi.yml
  format: yaml
  label: LedgerUp Events API
  slug: ledgerup-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-events-api-openapi.yml
- filename: ledgerup-grants-api-openapi.yml
  format: yaml
  label: LedgerUp Grants API
  slug: ledgerup-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-grants-api-openapi.yml
- filename: ledgerup-health-api-openapi.yml
  format: yaml
  label: LedgerUp Health API
  slug: ledgerup-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-health-api-openapi.yml
- filename: ledgerup-invoice-preview-api-openapi.yml
  format: yaml
  label: LedgerUp Invoice Preview API
  slug: ledgerup-invoice-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-invoice-preview-api-openapi.yml
- filename: ledgerup-metrics-api-openapi.yml
  format: yaml
  label: LedgerUp Metrics API
  slug: ledgerup-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-metrics-api-openapi.yml
- filename: ledgerup-prices-api-openapi.yml
  format: yaml
  label: LedgerUp Prices API
  slug: ledgerup-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-prices-api-openapi.yml
- filename: ledgerup-products-api-openapi.yml
  format: yaml
  label: LedgerUp Products API
  slug: ledgerup-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-products-api-openapi.yml
- filename: ledgerup-querying-api-openapi.yml
  format: yaml
  label: LedgerUp Querying API
  slug: ledgerup-querying-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-querying-api-openapi.yml
- filename: ledgerup-rate-cards-api-openapi.yml
  format: yaml
  label: LedgerUp Rate Cards API
  slug: ledgerup-rate-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-rate-cards-api-openapi.yml
- filename: ledgerup-refill-configurations-api-openapi.yml
  format: yaml
  label: LedgerUp Refill Configurations API
  slug: ledgerup-refill-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-refill-configurations-api-openapi.yml
- filename: ledgerup-test-api-openapi.yml
  format: yaml
  label: LedgerUp Test API
  slug: ledgerup-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerup/openapi/ledgerup-test-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ledgerup.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Feb  3 15:58:37 2027 GMT
  host: ledgerup.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LedgerUp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LedgerUp, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: LedgerUp
provider_slug: ledgerup
slug: ledgerup-domain-security
source_filename: ledgerup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ledgerup.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 15:58:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ledgerup.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ledgerup/security/ledgerup-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Accounts Receivable
- Billing
- Invoicing
- Collections
- Payment Reconciliation
- AI Agents
- Finance
---
