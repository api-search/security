---
api_specs:
- filename: bujeti-assets-api-openapi.yml
  format: yaml
  label: Bujeti Assets API
  slug: bujeti-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-assets-api-openapi.yml
- filename: bujeti-balances-api-openapi.yml
  format: yaml
  label: Bujeti Balances API
  slug: bujeti-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-balances-api-openapi.yml
- filename: bujeti-beneficiaries-api-openapi.yml
  format: yaml
  label: Bujeti Beneficiaries API
  slug: bujeti-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-beneficiaries-api-openapi.yml
- filename: bujeti-budgets-api-openapi.yml
  format: yaml
  label: Bujeti Budgets API
  slug: bujeti-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-budgets-api-openapi.yml
- filename: bujeti-card-requests-api-openapi.yml
  format: yaml
  label: Bujeti Card Requests API
  slug: bujeti-card-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-card-requests-api-openapi.yml
- filename: bujeti-cards-api-openapi.yml
  format: yaml
  label: Bujeti Cards API
  slug: bujeti-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-cards-api-openapi.yml
- filename: bujeti-categories-api-openapi.yml
  format: yaml
  label: Bujeti Categories API
  slug: bujeti-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-categories-api-openapi.yml
- filename: bujeti-invoices-api-openapi.yml
  format: yaml
  label: Bujeti Invoices API
  slug: bujeti-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-invoices-api-openapi.yml
- filename: bujeti-quotes-api-openapi.yml
  format: yaml
  label: Bujeti Quotes API
  slug: bujeti-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-quotes-api-openapi.yml
- filename: bujeti-requests-api-openapi.yml
  format: yaml
  label: Bujeti Requests API
  slug: bujeti-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-requests-api-openapi.yml
- filename: bujeti-transactions-api-openapi.yml
  format: yaml
  label: Bujeti Transactions API
  slug: bujeti-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-transactions-api-openapi.yml
- filename: bujeti-vendors-api-openapi.yml
  format: yaml
  label: Bujeti Vendors API
  slug: bujeti-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-vendors-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: bujeti.com
  spf: true
hosts:
- cert_expires: Feb 22 13:31:24 2027 GMT
  host: www.bujeti.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bujeti Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bujeti, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bujeti
provider_slug: bujeti
slug: bujeti-domain-security
source_filename: bujeti-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bujeti.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 13:31:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bujeti.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bujeti/security/bujeti-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- African Business
- Expense Management
- Corporate Cards
---
