---
api_specs:
- filename: pliant-account-entries-api-openapi.yml
  format: yaml
  label: Pliant Account Entries API
  slug: pliant-account-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-account-entries-api-openapi.yml
- filename: pliant-accounting-projects-api-openapi.yml
  format: yaml
  label: Pliant Accounting Projects API
  slug: pliant-accounting-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-accounting-projects-api-openapi.yml
- filename: pliant-accounting-teams-api-openapi.yml
  format: yaml
  label: Pliant Accounting Teams API
  slug: pliant-accounting-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-accounting-teams-api-openapi.yml
- filename: pliant-accounting-transactions-api-openapi.yml
  format: yaml
  label: Pliant Accounting Transactions API
  slug: pliant-accounting-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-accounting-transactions-api-openapi.yml
- filename: pliant-callbacks-api-openapi.yml
  format: yaml
  label: Pliant Callbacks API
  slug: pliant-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-callbacks-api-openapi.yml
- filename: pliant-card-accounts-api-openapi.yml
  format: yaml
  label: Pliant Card Accounts API
  slug: pliant-card-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-card-accounts-api-openapi.yml
- filename: pliant-card-controls-api-openapi.yml
  format: yaml
  label: Pliant Card Controls API
  slug: pliant-card-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-card-controls-api-openapi.yml
- filename: pliant-card-copilots-api-openapi.yml
  format: yaml
  label: Pliant Card Copilots API
  slug: pliant-card-copilots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-card-copilots-api-openapi.yml
- filename: pliant-card-sensitive-data-api-openapi.yml
  format: yaml
  label: Pliant Card Sensitive Data API
  slug: pliant-card-sensitive-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-card-sensitive-data-api-openapi.yml
- filename: pliant-cardholders-api-openapi.yml
  format: yaml
  label: Pliant Cardholders API
  slug: pliant-cardholders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-cardholders-api-openapi.yml
- filename: pliant-cards-api-openapi.yml
  format: yaml
  label: Pliant Cards API
  slug: pliant-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-cards-api-openapi.yml
- filename: pliant-custom-fields-api-openapi.yml
  format: yaml
  label: Pliant Custom Fields API
  slug: pliant-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-custom-fields-api-openapi.yml
- filename: pliant-organizations-api-openapi.yml
  format: yaml
  label: Pliant Organizations API
  slug: pliant-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-organizations-api-openapi.yml
- filename: pliant-payments-api-openapi.yml
  format: yaml
  label: Pliant Payments API
  slug: pliant-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-payments-api-openapi.yml
- filename: pliant-receipt-automatching-api-openapi.yml
  format: yaml
  label: Pliant Receipt Automatching API
  slug: pliant-receipt-automatching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-receipt-automatching-api-openapi.yml
- filename: pliant-receipts-api-openapi.yml
  format: yaml
  label: Pliant Receipts API
  slug: pliant-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-receipts-api-openapi.yml
- filename: pliant-statements-api-openapi.yml
  format: yaml
  label: Pliant Statements API
  slug: pliant-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-statements-api-openapi.yml
- filename: pliant-test-data-generator-sandbox-only-api-openapi.yml
  format: yaml
  label: Pliant Test Data Generator (Sandbox-only) API
  slug: pliant-test-data-generator-sandbox-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-test-data-generator-sandbox-only-api-openapi.yml
- filename: pliant-transactions-api-openapi.yml
  format: yaml
  label: Pliant Transactions API
  slug: pliant-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getpliant.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Jan 19 18:06:22 2027 GMT
  host: www.getpliant.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 14:05:47 2027 GMT
  host: customer-api.getpliant.com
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
- cert_expires: Jun 10 00:24:05 2027 GMT
  host: partner-api.getpliant.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pliant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pliant, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pliant
provider_slug: pliant
slug: pliant-domain-security
source_filename: pliant-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getpliant.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 18:06:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: customer-api.getpliant.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:05:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: partner-api.getpliant.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 00:24:05 2027 GMT\n  hsts: null\ndomains:\n- domain: getpliant.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  -\
  \ notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pliant/security/pliant-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Corporate Cards
- Card Issuing
- Spend Management
- Expense Management
- Fintech
- Cards-as-a-Service
- Banking as a Service
- Travel
- Accounting
---
