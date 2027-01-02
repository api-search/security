---
api_specs:
- filename: upflow-actions-api-openapi.yml
  format: yaml
  label: Upflow Actions API
  slug: upflow-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-actions-api-openapi.yml
- filename: upflow-assigned-users-api-openapi.yml
  format: yaml
  label: Upflow Assigned Users API
  slug: upflow-assigned-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-assigned-users-api-openapi.yml
- filename: upflow-bank-accounts-api-openapi.yml
  format: yaml
  label: Upflow Bank Accounts API
  slug: upflow-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-bank-accounts-api-openapi.yml
- filename: upflow-contacts-api-openapi.yml
  format: yaml
  label: Upflow Contacts API
  slug: upflow-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-contacts-api-openapi.yml
- filename: upflow-credit-notes-api-openapi.yml
  format: yaml
  label: Upflow Credit Notes API
  slug: upflow-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-credit-notes-api-openapi.yml
- filename: upflow-custom-fields-api-openapi.yml
  format: yaml
  label: Upflow Custom Fields API
  slug: upflow-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-custom-fields-api-openapi.yml
- filename: upflow-customers-api-openapi.yml
  format: yaml
  label: Upflow Customers API
  slug: upflow-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-customers-api-openapi.yml
- filename: upflow-dunning-plans-api-openapi.yml
  format: yaml
  label: Upflow Dunning Plans API
  slug: upflow-dunning-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-dunning-plans-api-openapi.yml
- filename: upflow-invoices-api-openapi.yml
  format: yaml
  label: Upflow Invoices API
  slug: upflow-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-invoices-api-openapi.yml
- filename: upflow-notes-api-openapi.yml
  format: yaml
  label: Upflow Notes API
  slug: upflow-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-notes-api-openapi.yml
- filename: upflow-operations-api-openapi.yml
  format: yaml
  label: Upflow Operations API
  slug: upflow-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-operations-api-openapi.yml
- filename: upflow-payments-api-openapi.yml
  format: yaml
  label: Upflow Payments API
  slug: upflow-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-payments-api-openapi.yml
- filename: upflow-refunds-api-openapi.yml
  format: yaml
  label: Upflow Refunds API
  slug: upflow-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-refunds-api-openapi.yml
- filename: upflow-users-api-openapi.yml
  format: yaml
  label: Upflow Users API
  slug: upflow-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-users-api-openapi.yml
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
  domain: upflow.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
  - slack
hosts:
- cert_expires: Mar  7 14:00:19 2027 GMT
  host: upflow.io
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
name: Upflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upflow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Upflow
provider_slug: upflow
slug: upflow-domain-security
source_filename: upflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upflow.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 14:00:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: upflow.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upflow/security/upflow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Accounts Receivable
- Collection
- Invoicing
- Payments
- Finance
- Cash Application
- MCP
---
