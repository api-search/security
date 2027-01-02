---
api_specs:
- filename: streamlined-customer-addresses-api-openapi.yml
  format: yaml
  label: Streamlined Customer addresses API
  slug: streamlined-customer-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customer-addresses-api-openapi.yml
- filename: streamlined-customer-applications-api-openapi.yml
  format: yaml
  label: Streamlined Customer applications API
  slug: streamlined-customer-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customer-applications-api-openapi.yml
- filename: streamlined-customer-files-api-openapi.yml
  format: yaml
  label: Streamlined Customer files API
  slug: streamlined-customer-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customer-files-api-openapi.yml
- filename: streamlined-customer-groups-api-openapi.yml
  format: yaml
  label: Streamlined Customer groups API
  slug: streamlined-customer-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customer-groups-api-openapi.yml
- filename: streamlined-customers-api-openapi.yml
  format: yaml
  label: Streamlined Customers API
  slug: streamlined-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customers-api-openapi.yml
- filename: streamlined-deposit-links-api-openapi.yml
  format: yaml
  label: Streamlined Deposit links API
  slug: streamlined-deposit-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-deposit-links-api-openapi.yml
- filename: streamlined-invoices-api-openapi.yml
  format: yaml
  label: Streamlined Invoices API
  slug: streamlined-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-invoices-api-openapi.yml
- filename: streamlined-orders-api-openapi.yml
  format: yaml
  label: Streamlined Orders API
  slug: streamlined-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-orders-api-openapi.yml
- filename: streamlined-payouts-api-openapi.yml
  format: yaml
  label: Streamlined Payouts API
  slug: streamlined-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-payouts-api-openapi.yml
- filename: streamlined-products-api-openapi.yml
  format: yaml
  label: Streamlined Products API
  slug: streamlined-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-products-api-openapi.yml
- filename: streamlined-reports-api-openapi.yml
  format: yaml
  label: Streamlined Reports API
  slug: streamlined-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-reports-api-openapi.yml
- filename: streamlined-signup-api-openapi.yml
  format: yaml
  label: Streamlined Signup API
  slug: streamlined-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-signup-api-openapi.yml
- filename: streamlined-transactions-api-openapi.yml
  format: yaml
  label: Streamlined Transactions API
  slug: streamlined-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-transactions-api-openapi.yml
- filename: streamlined-webhooks-api-openapi.yml
  format: yaml
  label: Streamlined Webhooks API
  slug: streamlined-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: streamlinedpayments.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - hubspot
  - microsoft
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 10 21:09:41 2027 GMT
  host: www.streamlinedpayments.com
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
name: Streamlined Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Streamlined, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Streamlined
provider_slug: streamlined
slug: streamlined-domain-security
source_filename: streamlined-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.streamlinedpayments.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:09:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: streamlinedpayments.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - hubspot\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/streamlined/security/streamlined-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- B2B Payments
- Invoicing
- Accounts Receivable
- Order-to-Cash
- Reconciliation
- MCP
---
