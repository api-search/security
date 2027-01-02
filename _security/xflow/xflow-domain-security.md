---
api_specs:
- filename: xflow-accounts-api-openapi.yml
  format: yaml
  label: Xflow Accounts API
  slug: xflow-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-accounts-api-openapi.yml
- filename: xflow-addresses-api-openapi.yml
  format: yaml
  label: Xflow Addresses API
  slug: xflow-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-addresses-api-openapi.yml
- filename: xflow-balance-api-openapi.yml
  format: yaml
  label: Xflow Balance API
  slug: xflow-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-balance-api-openapi.yml
- filename: xflow-deposits-api-openapi.yml
  format: yaml
  label: Xflow Deposits API
  slug: xflow-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-deposits-api-openapi.yml
- filename: xflow-events-api-openapi.yml
  format: yaml
  label: Xflow Events API
  slug: xflow-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-events-api-openapi.yml
- filename: xflow-files-api-openapi.yml
  format: yaml
  label: Xflow Files API
  slug: xflow-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-files-api-openapi.yml
- filename: xflow-payments-api-openapi.yml
  format: yaml
  label: Xflow Payments API
  slug: xflow-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-payments-api-openapi.yml
- filename: xflow-payouts-api-openapi.yml
  format: yaml
  label: Xflow Payouts API
  slug: xflow-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-payouts-api-openapi.yml
- filename: xflow-persons-api-openapi.yml
  format: yaml
  label: Xflow Persons API
  slug: xflow-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-persons-api-openapi.yml
- filename: xflow-quotes-api-openapi.yml
  format: yaml
  label: Xflow Quotes API
  slug: xflow-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-quotes-api-openapi.yml
- filename: xflow-receivables-api-openapi.yml
  format: yaml
  label: Xflow Receivables API
  slug: xflow-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-receivables-api-openapi.yml
- filename: xflow-transfers-api-openapi.yml
  format: yaml
  label: Xflow Transfers API
  slug: xflow-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-transfers-api-openapi.yml
- filename: xflow-account-settings-api-openapi.yml
  format: yaml
  label: Xflow Account Settings API
  slug: xflow-account-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-account-settings-api-openapi.yml
- filename: xflow-balance-transactions-api-openapi.yml
  format: yaml
  label: Xflow Balance Transactions API
  slug: xflow-balance-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-balance-transactions-api-openapi.yml
- filename: xflow-exchange-rates-api-openapi.yml
  format: yaml
  label: Xflow Exchange Rates API
  slug: xflow-exchange-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-exchange-rates-api-openapi.yml
- filename: xflow-fee-plans-api-openapi.yml
  format: yaml
  label: Xflow Fee Plans API
  slug: xflow-fee-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-fee-plans-api-openapi.yml
- filename: xflow-payment-links-api-openapi.yml
  format: yaml
  label: Xflow Payment Links API
  slug: xflow-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-payment-links-api-openapi.yml
- filename: xflow-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Xflow Webhook Endpoints API
  slug: xflow-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xflow/openapi/xflow-webhook-endpoints-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xflowpay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jan 17 13:40:07 2027 GMT
  host: www.xflowpay.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: dashboard.xflowpay.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: docs.xflowpay.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Xflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xflow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Xflow
provider_slug: xflow
slug: xflow-domain-security
source_filename: xflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xflowpay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 13:40:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dashboard.xflowpay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.xflowpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: xflowpay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xflow/security/xflow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Cross-Border Payments
- Fintech
- India
- Foreign Exchange
- Invoicing
- Payouts
---
