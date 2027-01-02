---
api_specs:
- filename: butn-authentication-api-openapi.yml
  format: yaml
  label: Butn Authentication API
  slug: butn-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-authentication-api-openapi.yml
- filename: butn-bank-feed-api-openapi.yml
  format: yaml
  label: Butn Bank Feed API
  slug: butn-bank-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-bank-feed-api-openapi.yml
- filename: butn-debtor-history-summary-api-openapi.yml
  format: yaml
  label: Butn Debtor History Summary API
  slug: butn-debtor-history-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-debtor-history-summary-api-openapi.yml
- filename: butn-end-user-status-callback-webhook-api-openapi.yml
  format: yaml
  label: Butn End User Status - Callback/Webhook API
  slug: butn-end-user-status-callback-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-end-user-status-callback-webhook-api-openapi.yml
- filename: butn-end-user-status-get-api-openapi.yml
  format: yaml
  label: Butn End User Status (GET) API
  slug: butn-end-user-status-get-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-end-user-status-get-api-openapi.yml
- filename: butn-end-user-status-post-api-openapi.yml
  format: yaml
  label: Butn End User Status (POST) API
  slug: butn-end-user-status-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-end-user-status-post-api-openapi.yml
- filename: butn-payment-schedule-api-openapi.yml
  format: yaml
  label: Butn Payment Schedule API
  slug: butn-payment-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-payment-schedule-api-openapi.yml
- filename: butn-register-and-transact-api-openapi.yml
  format: yaml
  label: Butn Register and Transact API
  slug: butn-register-and-transact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-register-and-transact-api-openapi.yml
- filename: butn-register-api-openapi.yml
  format: yaml
  label: Butn Register API
  slug: butn-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-register-api-openapi.yml
- filename: butn-transaction-api-openapi.yml
  format: yaml
  label: Butn Transaction API
  slug: butn-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-transaction-api-openapi.yml
- filename: butn-transaction-reconciled-api-openapi.yml
  format: yaml
  label: Butn Transaction Reconciled API
  slug: butn-transaction-reconciled-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-transaction-reconciled-api-openapi.yml
- filename: butn-transaction-status-api-openapi.yml
  format: yaml
  label: Butn Transaction Status API
  slug: butn-transaction-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-transaction-status-api-openapi.yml
- filename: butn-transaction-status-callback-webhook-api-openapi.yml
  format: yaml
  label: Butn Transaction Status - Callback/Webhook API
  slug: butn-transaction-status-callback-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-transaction-status-callback-webhook-api-openapi.yml
- filename: butn-user-inactive-api-openapi.yml
  format: yaml
  label: Butn User Inactive API
  slug: butn-user-inactive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-user-inactive-api-openapi.yml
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
  domain: butn.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 12:18:15 2027 GMT
  host: www.butn.co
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Butn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Butn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Butn
provider_slug: butn
slug: butn-domain-security
source_filename: butn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.butn.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:18:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: butn.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/butn/security/butn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Australia
- Embedded Finance
- Invoice Finance
- Accounts Receivable
- Accounts Payable
- B2B BNPL
- Business Lending
- Cash Flow
- Working Capital
---
