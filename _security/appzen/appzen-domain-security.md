---
api_specs:
- filename: appzen-chart-of-accounts-api-openapi.yml
  format: yaml
  label: AppZen Chart of Accounts API
  slug: appzen-chart-of-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-chart-of-accounts-api-openapi.yml
- filename: appzen-custom-data-sets-api-openapi.yml
  format: yaml
  label: AppZen Custom Data Sets API
  slug: appzen-custom-data-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-custom-data-sets-api-openapi.yml
- filename: appzen-documents-api-openapi.yml
  format: yaml
  label: AppZen Documents API
  slug: appzen-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-documents-api-openapi.yml
- filename: appzen-entities-api-openapi.yml
  format: yaml
  label: AppZen Entities API
  slug: appzen-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-entities-api-openapi.yml
- filename: appzen-externally-processed-invoices-api-openapi.yml
  format: yaml
  label: AppZen Externally Processed Invoices API
  slug: appzen-externally-processed-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-externally-processed-invoices-api-openapi.yml
- filename: appzen-goods-receipt-api-openapi.yml
  format: yaml
  label: AppZen Goods Receipt API
  slug: appzen-goods-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-goods-receipt-api-openapi.yml
- filename: appzen-invoice-audit-results-api-openapi.yml
  format: yaml
  label: AppZen Invoice Audit Results API
  slug: appzen-invoice-audit-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-invoice-audit-results-api-openapi.yml
- filename: appzen-invoice-status-sync-api-openapi.yml
  format: yaml
  label: AppZen Invoice Status Sync API
  slug: appzen-invoice-status-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-invoice-status-sync-api-openapi.yml
- filename: appzen-invoices-api-openapi.yml
  format: yaml
  label: AppZen Invoices API
  slug: appzen-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-invoices-api-openapi.yml
- filename: appzen-lookup-item-api-openapi.yml
  format: yaml
  label: AppZen Lookup Item API
  slug: appzen-lookup-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-lookup-item-api-openapi.yml
- filename: appzen-lookup-table-api-openapi.yml
  format: yaml
  label: AppZen Lookup Table API
  slug: appzen-lookup-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-lookup-table-api-openapi.yml
- filename: appzen-payment-terms-api-openapi.yml
  format: yaml
  label: AppZen Payment Terms API
  slug: appzen-payment-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-payment-terms-api-openapi.yml
- filename: appzen-processed-invoices-api-openapi.yml
  format: yaml
  label: AppZen Processed Invoices API
  slug: appzen-processed-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-processed-invoices-api-openapi.yml
- filename: appzen-purchase-orders-api-openapi.yml
  format: yaml
  label: AppZen Purchase Orders API
  slug: appzen-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-purchase-orders-api-openapi.yml
- filename: appzen-suppliers-api-openapi.yml
  format: yaml
  label: AppZen Suppliers API
  slug: appzen-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-suppliers-api-openapi.yml
- filename: appzen-tax-master-api-openapi.yml
  format: yaml
  label: AppZen Tax Master API
  slug: appzen-tax-master-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-tax-master-api-openapi.yml
- filename: appzen-unit-of-measures-api-openapi.yml
  format: yaml
  label: AppZen Unit of Measures API
  slug: appzen-unit-of-measures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-unit-of-measures-api-openapi.yml
- filename: appzen-user-groups-api-openapi.yml
  format: yaml
  label: AppZen User Groups API
  slug: appzen-user-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-user-groups-api-openapi.yml
- filename: appzen-vat-api-openapi.yml
  format: yaml
  label: AppZen Vat API
  slug: appzen-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appzen/openapi/appzen-vat-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "trust-provider.com"
  - 0 issuewild "usertrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: appzen.com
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
  - microsoft
hosts:
- cert_expires: Feb  8 18:36:42 2027 GMT
  host: appzen.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 20:01:13 2027 GMT
  host: api-docs.appzen.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jun  2 04:43:11 2027 GMT
  host: api.appzen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AppZen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AppZen, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AppZen
provider_slug: appzen
slug: appzen-domain-security
source_filename: appzen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appzen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:36:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.appzen.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 20:01:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.appzen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 04:43:11 2027 GMT\n  hsts: null\ndomains:\n- domain: appzen.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"trust-provider.com\"\n  - 0 issuewild \"usertrust.com\"\n  spf:\
  \ true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appzen/security/appzen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Accounts Payable
- Expense Management
- Invoice Processing
- Spend Audit
- Artificial Intelligence
- ERP Integration
---
