---
api_specs:
- filename: tabula-auth-api-openapi.yml
  format: yaml
  label: Tabula Auth API
  slug: tabula-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-auth-api-openapi.yml
- filename: tabula-cash-books-api-openapi.yml
  format: yaml
  label: Tabula Cash books API
  slug: tabula-cash-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-cash-books-api-openapi.yml
- filename: tabula-customer-invoices-api-openapi.yml
  format: yaml
  label: Tabula Customer invoices API
  slug: tabula-customer-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-customer-invoices-api-openapi.yml
- filename: tabula-documents-api-openapi.yml
  format: yaml
  label: Tabula Documents API
  slug: tabula-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-documents-api-openapi.yml
- filename: tabula-invoice-settings-api-openapi.yml
  format: yaml
  label: Tabula Invoice settings API
  slug: tabula-invoice-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-invoice-settings-api-openapi.yml
- filename: tabula-payment-reminders-api-openapi.yml
  format: yaml
  label: Tabula Payment reminders API
  slug: tabula-payment-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-payment-reminders-api-openapi.yml
- filename: tabula-products-api-openapi.yml
  format: yaml
  label: Tabula Products API
  slug: tabula-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-products-api-openapi.yml
- filename: tabula-recurring-invoices-api-openapi.yml
  format: yaml
  label: Tabula Recurring invoices API
  slug: tabula-recurring-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-recurring-invoices-api-openapi.yml
- filename: tabula-sales-documents-api-openapi.yml
  format: yaml
  label: Tabula Sales documents API
  slug: tabula-sales-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-sales-documents-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tabula.de
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 13:35:27 2027 GMT
  host: www.tabula.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tabula Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tabula, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tabula
provider_slug: tabula
slug: tabula-domain-security
source_filename: tabula-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tabula.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 13:35:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tabula.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tabula/security/tabula-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Accounting
- Bookkeeping
- E-Invoicing
- Invoicing
- Tax
- Artificial Intelligence
- Germany
- DATEV
---
