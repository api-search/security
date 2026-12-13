---
api_specs:
- filename: candis-core-data-api-openapi.yml
  format: yaml
  label: Candis Core Data API
  slug: candis-core-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candis/openapi/candis-core-data-api-openapi.yml
- filename: candis-exports-api-openapi.yml
  format: yaml
  label: Candis Exports API
  slug: candis-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candis/openapi/candis-exports-api-openapi.yml
- filename: candis-invoices-api-openapi.yml
  format: yaml
  label: Candis Invoices API
  slug: candis-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candis/openapi/candis-invoices-api-openapi.yml
- filename: candis-organizations-api-openapi.yml
  format: yaml
  label: Candis Organizations API
  slug: candis-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candis/openapi/candis-organizations-api-openapi.yml
- filename: candis-purchase-requests-api-openapi.yml
  format: yaml
  label: Candis Purchase Requests API
  slug: candis-purchase-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candis/openapi/candis-purchase-requests-api-openapi.yml
- filename: candis-reimbursements-api-openapi.yml
  format: yaml
  label: Candis Reimbursements API
  slug: candis-reimbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candis/openapi/candis-reimbursements-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: candis.io
  spf: true
hosts:
- cert_expires: Jan 17 10:07:19 2027 GMT
  host: www.candis.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 11 22:16:15 2027 GMT
  host: developer.candis.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: api.candis.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Candis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Candis, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Candis
provider_slug: candis
slug: candis-domain-security
source_filename: candis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.candis.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 10:07:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.candis.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 22:16:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.candis.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: candis.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/candis/security/candis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Accounts Payable
- Spend Management
- Invoice Management
- Financial Process Automation
- Accounting
- DATEV
- OCR
- Germany
---
