---
api_specs:
- filename: sage-bank-accounts-api-openapi.yml
  format: yaml
  label: Sage Bank Accounts API
  slug: sage-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage/openapi/sage-bank-accounts-api-openapi.yml
- filename: sage-business-api-openapi.yml
  format: yaml
  label: Sage Business API
  slug: sage-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage/openapi/sage-business-api-openapi.yml
- filename: sage-contacts-api-openapi.yml
  format: yaml
  label: Sage Contacts API
  slug: sage-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage/openapi/sage-contacts-api-openapi.yml
- filename: sage-ledger-accounts-api-openapi.yml
  format: yaml
  label: Sage Ledger Accounts API
  slug: sage-ledger-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage/openapi/sage-ledger-accounts-api-openapi.yml
- filename: sage-payments-api-openapi.yml
  format: yaml
  label: Sage Payments API
  slug: sage-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage/openapi/sage-payments-api-openapi.yml
- filename: sage-products-api-openapi.yml
  format: yaml
  label: Sage Products API
  slug: sage-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage/openapi/sage-products-api-openapi.yml
- filename: sage-purchase-invoices-api-openapi.yml
  format: yaml
  label: Sage Purchase Invoices API
  slug: sage-purchase-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage/openapi/sage-purchase-invoices-api-openapi.yml
- filename: sage-sales-invoices-api-openapi.yml
  format: yaml
  label: Sage Sales Invoices API
  slug: sage-sales-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage/openapi/sage-sales-invoices-api-openapi.yml
- filename: sage-tax-rates-api-openapi.yml
  format: yaml
  label: Sage Tax Rates API
  slug: sage-tax-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage/openapi/sage-tax-rates-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sage.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - webex
hosts:
- cert_expires: Jan 25 08:54:54 2027 GMT
  host: developer.sage.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: www.sage.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 25 09:16:55 2027 GMT
  host: api.accounting.sage.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sage Group plc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sage Group plc, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sage Group plc
provider_slug: sage
slug: sage-domain-security
source_filename: sage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.sage.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 08:54:54 2027 GMT\n  hsts: null\n- host: www.sage.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: null\n- host: api.accounting.sage.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 09:16:55 2027 GMT\n  hsts: null\ndomains:\n- domain: sage.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n \
  \ - google\n  - microsoft\n  - miro\n  - openai\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sage/security/sage-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Accounting
- Business Management
- Cloud Software
- ERP
- Payroll
- Human Resources
---
