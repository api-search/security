---
api_specs:
- filename: zoho-invoice-contacts-api-openapi.yml
  format: yaml
  label: Zoho Invoice Contacts API
  slug: zoho-invoice-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-contacts-api-openapi.yml
- filename: zoho-invoice-credit-notes-api-openapi.yml
  format: yaml
  label: Zoho Invoice Credit Notes API
  slug: zoho-invoice-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-credit-notes-api-openapi.yml
- filename: zoho-invoice-estimates-api-openapi.yml
  format: yaml
  label: Zoho Invoice Estimates API
  slug: zoho-invoice-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-estimates-api-openapi.yml
- filename: zoho-invoice-invoices-api-openapi.yml
  format: yaml
  label: Zoho Invoice Invoices API
  slug: zoho-invoice-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-invoices-api-openapi.yml
- filename: zoho-invoice-organizations-api-openapi.yml
  format: yaml
  label: Zoho Invoice Organizations API
  slug: zoho-invoice-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-organizations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zoho.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - hubspot
  - openai
  - postman
  - zoom
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zohoapis.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - postman
  - zoom
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.zoho.com
  hsts: true
  hsts_max_age: 64072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: www.zohoapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zoho Invoice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoho Invoice, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zoho Invoice
provider_slug: zoho-invoice
slug: zoho-invoice-domain-security
source_filename: zoho-invoice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zoho.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 64072000\n- host: www.zohoapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zoho.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - openai\n  - postman\n  - zoom\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ zohoapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - postman\n  - zoom\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoho-invoice/security/zoho-invoice-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Invoicing
- Accounting
- Small Business
- Billing
- Expense Tracking
- Software-as-a-Service
---
