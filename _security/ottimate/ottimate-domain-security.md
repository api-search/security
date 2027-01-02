---
api_specs:
- filename: ottimate-accounts-api-openapi.yml
  format: yaml
  label: Ottimate Accounts API
  slug: ottimate-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ottimate/openapi/ottimate-accounts-api-openapi.yml
- filename: ottimate-batch-api-openapi.yml
  format: yaml
  label: Ottimate Batch API
  slug: ottimate-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ottimate/openapi/ottimate-batch-api-openapi.yml
- filename: ottimate-catalog-api-openapi.yml
  format: yaml
  label: Ottimate Catalog API
  slug: ottimate-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ottimate/openapi/ottimate-catalog-api-openapi.yml
- filename: ottimate-dimensions-api-openapi.yml
  format: yaml
  label: Ottimate Dimensions API
  slug: ottimate-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ottimate/openapi/ottimate-dimensions-api-openapi.yml
- filename: ottimate-invoices-api-openapi.yml
  format: yaml
  label: Ottimate Invoices API
  slug: ottimate-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ottimate/openapi/ottimate-invoices-api-openapi.yml
- filename: ottimate-oauth-api-openapi.yml
  format: yaml
  label: Ottimate OAuth API
  slug: ottimate-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ottimate/openapi/ottimate-oauth-api-openapi.yml
- filename: ottimate-receipts-api-openapi.yml
  format: yaml
  label: Ottimate Receipts API
  slug: ottimate-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ottimate/openapi/ottimate-receipts-api-openapi.yml
- filename: ottimate-vendors-api-openapi.yml
  format: yaml
  label: Ottimate Vendors API
  slug: ottimate-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ottimate/openapi/ottimate-vendors-api-openapi.yml
- filename: ottimate-purchase-orders-api-openapi.yml
  format: yaml
  label: Ottimate Purchase Orders API
  slug: ottimate-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ottimate/openapi/ottimate-purchase-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ottimate.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  7 23:28:53 2027 GMT
  host: ottimate.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 04:21:29 2027 GMT
  host: docs.ottimate.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  6 15:53:24 2027 GMT
  host: api.ottimate.com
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
name: Ottimate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ottimate, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ottimate
provider_slug: ottimate
slug: ottimate-domain-security
source_filename: ottimate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ottimate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:28:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.ottimate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:21:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ottimate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 15:53:24 2027 GMT\n  hsts: null\ndomains:\n- domain: ottimate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ottimate/security/ottimate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise Saas
- Accounts Payable
- Invoice Automation
- Payments
- Fintech
- Restaurant
- Procurement
- Spend Management
- ERP Integration
---
