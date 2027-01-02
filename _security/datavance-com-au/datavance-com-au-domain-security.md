---
api_specs:
- filename: datavance-com-au-approvals-api-openapi.yml
  format: yaml
  label: DataVance Approvals API
  slug: datavance-com-au-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-approvals-api-openapi.yml
- filename: datavance-com-au-e-invoice-validation-api-openapi.yml
  format: yaml
  label: DataVance e-Invoice Validation API
  slug: datavance-com-au-e-invoice-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-e-invoice-validation-api-openapi.yml
- filename: datavance-com-au-erp-export-api-openapi.yml
  format: yaml
  label: DataVance ERP Export API
  slug: datavance-com-au-erp-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-erp-export-api-openapi.yml
- filename: datavance-com-au-peppol-participant-lookup-api-openapi.yml
  format: yaml
  label: DataVance Peppol Participant Lookup API
  slug: datavance-com-au-peppol-participant-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-peppol-participant-lookup-api-openapi.yml
- filename: datavance-com-au-purchase-orders-receipts-api-openapi.yml
  format: yaml
  label: DataVance Purchase Orders & Receipts API
  slug: datavance-com-au-purchase-orders-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-purchase-orders-receipts-api-openapi.yml
- filename: datavance-com-au-receipts-api-openapi.yml
  format: yaml
  label: DataVance Receipts API
  slug: datavance-com-au-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-receipts-api-openapi.yml
- filename: datavance-com-au-tax-validation-api-openapi.yml
  format: yaml
  label: DataVance Tax Validation API
  slug: datavance-com-au-tax-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-tax-validation-api-openapi.yml
- filename: datavance-com-au-usage-metrics-api-openapi.yml
  format: yaml
  label: DataVance Usage & Metrics API
  slug: datavance-com-au-usage-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-usage-metrics-api-openapi.yml
- filename: datavance-com-au-vendors-api-openapi.yml
  format: yaml
  label: DataVance Vendors API
  slug: datavance-com-au-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-vendors-api-openapi.yml
- filename: datavance-com-au-webhooks-api-openapi.yml
  format: yaml
  label: DataVance Webhooks API
  slug: datavance-com-au-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-webhooks-api-openapi.yml
- filename: datavance-com-au-invoices-api-openapi.yml
  format: yaml
  label: DataVance Invoices API
  slug: datavance-com-au-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-invoices-api-openapi.yml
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
  domain: datavance.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 18:34:50 2027 GMT
  host: datavance.com.au
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DataVance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataVance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DataVance
provider_slug: datavance-com-au
slug: datavance-com-au-domain-security
source_filename: datavance-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datavance.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 18:34:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: datavance.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datavance-com-au/security/datavance-com-au-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Invoices
- Accounts Payable
- Receipts
- Expenses
- E-Invoicing
- Peppol
- ABN Validation
- Fraud Prevention
- Australia
---
