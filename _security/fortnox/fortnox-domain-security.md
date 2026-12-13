---
api_specs:
- filename: fortnox-asyncapi.yml
  format: yaml
  label: Fortnox Topics WebSocket API
  slug: fortnox-topics-websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/fortnox/asyncapi/fortnox-asyncapi.yml
- filename: fortnox-accounts-api-openapi.yml
  format: yaml
  label: Fortnox Accounts API
  slug: fortnox-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnox/openapi/fortnox-accounts-api-openapi.yml
- filename: fortnox-articles-api-openapi.yml
  format: yaml
  label: Fortnox Articles API
  slug: fortnox-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnox/openapi/fortnox-articles-api-openapi.yml
- filename: fortnox-customers-api-openapi.yml
  format: yaml
  label: Fortnox Customers API
  slug: fortnox-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnox/openapi/fortnox-customers-api-openapi.yml
- filename: fortnox-financial-years-api-openapi.yml
  format: yaml
  label: Fortnox Financial Years API
  slug: fortnox-financial-years-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnox/openapi/fortnox-financial-years-api-openapi.yml
- filename: fortnox-invoices-api-openapi.yml
  format: yaml
  label: Fortnox Invoices API
  slug: fortnox-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnox/openapi/fortnox-invoices-api-openapi.yml
- filename: fortnox-offers-api-openapi.yml
  format: yaml
  label: Fortnox Offers API
  slug: fortnox-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnox/openapi/fortnox-offers-api-openapi.yml
- filename: fortnox-orders-api-openapi.yml
  format: yaml
  label: Fortnox Orders API
  slug: fortnox-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnox/openapi/fortnox-orders-api-openapi.yml
- filename: fortnox-projects-api-openapi.yml
  format: yaml
  label: Fortnox Projects API
  slug: fortnox-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnox/openapi/fortnox-projects-api-openapi.yml
- filename: fortnox-supplier-invoices-api-openapi.yml
  format: yaml
  label: Fortnox Supplier Invoices API
  slug: fortnox-supplier-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnox/openapi/fortnox-supplier-invoices-api-openapi.yml
- filename: fortnox-suppliers-api-openapi.yml
  format: yaml
  label: Fortnox Suppliers API
  slug: fortnox-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnox/openapi/fortnox-suppliers-api-openapi.yml
- filename: fortnox-vouchers-api-openapi.yml
  format: yaml
  label: Fortnox Vouchers API
  slug: fortnox-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnox/openapi/fortnox-vouchers-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: fortnox.se
  spf: true
hosts:
- cert_expires: Jun 21 15:42:53 2027 GMT
  host: www.fortnox.se
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 21 15:42:53 2027 GMT
  host: ws.fortnox.se
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 21 15:42:53 2027 GMT
  host: api.fortnox.se
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fortnox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fortnox, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Fortnox
provider_slug: fortnox
slug: fortnox-domain-security
source_filename: fortnox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fortnox.se\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 15:42:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ws.fortnox.se\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 15:42:53 2027 GMT\n  hsts: null\n- host: api.fortnox.se\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 15:42:53 2027 GMT\n  hsts: null\ndomains:\n- domain: fortnox.se\n  dnssec: true\n  caa:\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fortnox/security/fortnox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Accounting
- ERP
- Invoicing
- Bookkeeping
- Sweden
- Nordic
- Finance
- Vouchers
- Customers
- Software-as-a-Service
- Real-Time
---
