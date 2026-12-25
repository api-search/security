---
api_specs:
- filename: usedots-com-accounts-payable-api-openapi.yml
  format: yaml
  label: Dots Accounts Payable API
  slug: usedots-com-accounts-payable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-accounts-payable-api-openapi.yml
- filename: usedots-com-apps-api-openapi.yml
  format: yaml
  label: Dots Apps API
  slug: usedots-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-apps-api-openapi.yml
- filename: usedots-com-invoices-api-openapi.yml
  format: yaml
  label: Dots Invoices API
  slug: usedots-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-invoices-api-openapi.yml
- filename: usedots-com-metrics-api-openapi.yml
  format: yaml
  label: Dots Metrics API
  slug: usedots-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-metrics-api-openapi.yml
- filename: usedots-com-organizations-api-openapi.yml
  format: yaml
  label: Dots Organizations API
  slug: usedots-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-organizations-api-openapi.yml
- filename: usedots-com-payment-customers-api-openapi.yml
  format: yaml
  label: Dots Payment Customers API
  slug: usedots-com-payment-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-payment-customers-api-openapi.yml
- filename: usedots-com-payments-api-openapi.yml
  format: yaml
  label: Dots Payments API
  slug: usedots-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-payments-api-openapi.yml
- filename: usedots-com-payout-batches-api-openapi.yml
  format: yaml
  label: Dots Payout Batches API
  slug: usedots-com-payout-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-payout-batches-api-openapi.yml
- filename: usedots-com-payout-links-api-openapi.yml
  format: yaml
  label: Dots Payout Links API
  slug: usedots-com-payout-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-payout-links-api-openapi.yml
- filename: usedots-com-payout-requests-api-openapi.yml
  format: yaml
  label: Dots Payout Requests API
  slug: usedots-com-payout-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-payout-requests-api-openapi.yml
- filename: usedots-com-transfer-batches-api-openapi.yml
  format: yaml
  label: Dots Transfer Batches API
  slug: usedots-com-transfer-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-transfer-batches-api-openapi.yml
- filename: usedots-com-transfers-api-openapi.yml
  format: yaml
  label: Dots Transfers API
  slug: usedots-com-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-transfers-api-openapi.yml
- filename: usedots-com-flows-api-openapi.yml
  format: yaml
  label: Dots Flows API
  slug: usedots-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-flows-api-openapi.yml
- filename: usedots-com-payouts-api-openapi.yml
  format: yaml
  label: Dots Payouts API
  slug: usedots-com-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-payouts-api-openapi.yml
- filename: usedots-com-transactions-api-openapi.yml
  format: yaml
  label: Dots Transactions API
  slug: usedots-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-transactions-api-openapi.yml
- filename: usedots-com-users-api-openapi.yml
  format: yaml
  label: Dots Users API
  slug: usedots-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedots-com/openapi/usedots-com-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usedots.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Feb 20 20:32:51 2027 GMT
  host: usedots.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dots Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dots, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Dots
provider_slug: usedots-com
slug: usedots-com-domain-security
source_filename: usedots-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usedots.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:32:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usedots.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usedots-com/security/usedots-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Payouts
- Fintech
- Global Payouts
- Contractor Payments
- Tax Compliance
---
