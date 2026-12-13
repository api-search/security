---
api_specs:
- filename: zoho-books-contacts-api-openapi.yml
  format: yaml
  label: Zoho Books Contacts API
  slug: zoho-books-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-books/openapi/zoho-books-contacts-api-openapi.yml
- filename: zoho-books-invoices-api-openapi.yml
  format: yaml
  label: Zoho Books Invoices API
  slug: zoho-books-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-books/openapi/zoho-books-invoices-api-openapi.yml
- filename: zoho-books-items-api-openapi.yml
  format: yaml
  label: Zoho Books Items API
  slug: zoho-books-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-books/openapi/zoho-books-items-api-openapi.yml
- filename: zoho-books-organizations-api-openapi.yml
  format: yaml
  label: Zoho Books Organizations API
  slug: zoho-books-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-books/openapi/zoho-books-organizations-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: zoho.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: zohoapis.com
  spf: true
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.zoho.com
  hsts: true
  hsts_max_age: 64072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: www.zohoapis.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zoho Books Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoho Books, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zoho Books
provider_slug: zoho-books
slug: zoho-books-domain-security
source_filename: zoho-books-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zoho.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 64072000\n- host: www.zohoapis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zoho.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n- domain: zohoapis.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoho-books/security/zoho-books-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounting
- Bookkeeping
- Invoicing
- Expenses
- Banking
- Small Business
- GST
- VAT
- Zoho
---
