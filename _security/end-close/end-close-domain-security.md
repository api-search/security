---
api_specs:
- filename: end-close-bank-account-balances-api-openapi.yml
  format: yaml
  label: End Close Bank Account Balances API
  slug: end-close-bank-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-bank-account-balances-api-openapi.yml
- filename: end-close-bank-accounts-api-openapi.yml
  format: yaml
  label: End Close Bank Accounts API
  slug: end-close-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-bank-accounts-api-openapi.yml
- filename: end-close-bulk-requests-api-openapi.yml
  format: yaml
  label: End Close Bulk Requests API
  slug: end-close-bulk-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-bulk-requests-api-openapi.yml
- filename: end-close-data-stream-property-definitions-api-openapi.yml
  format: yaml
  label: End Close Data Stream Property Definitions API
  slug: end-close-data-stream-property-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-data-stream-property-definitions-api-openapi.yml
- filename: end-close-data-streams-api-openapi.yml
  format: yaml
  label: End Close Data Streams API
  slug: end-close-data-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-data-streams-api-openapi.yml
- filename: end-close-reconciliation-exceptions-api-openapi.yml
  format: yaml
  label: End Close Reconciliation Exceptions API
  slug: end-close-reconciliation-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-reconciliation-exceptions-api-openapi.yml
- filename: end-close-reconciliation-matches-api-openapi.yml
  format: yaml
  label: End Close Reconciliation Matches API
  slug: end-close-reconciliation-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-reconciliation-matches-api-openapi.yml
- filename: end-close-reconciliation-rules-api-openapi.yml
  format: yaml
  label: End Close Reconciliation Rules API
  slug: end-close-reconciliation-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-reconciliation-rules-api-openapi.yml
- filename: end-close-reconciliation-stories-api-openapi.yml
  format: yaml
  label: End Close Reconciliation Stories API
  slug: end-close-reconciliation-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-reconciliation-stories-api-openapi.yml
- filename: end-close-reconciliations-api-openapi.yml
  format: yaml
  label: End Close Reconciliations API
  slug: end-close-reconciliations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-reconciliations-api-openapi.yml
- filename: end-close-records-api-openapi.yml
  format: yaml
  label: End Close Records API
  slug: end-close-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-records-api-openapi.yml
- filename: end-close-end-close-api-api-openapi.yml
  format: yaml
  label: End Close End Close API
  slug: end-close-end-close-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-end-close-api-api-openapi.yml
- filename: end-close-agents-api-openapi.yml
  format: yaml
  label: End Close Agents API
  slug: end-close-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-agents-api-openapi.yml
- filename: end-close-file-imports-api-openapi.yml
  format: yaml
  label: End Close File Imports API
  slug: end-close-file-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-file-imports-api-openapi.yml
- filename: end-close-relays-api-openapi.yml
  format: yaml
  label: End Close Relays API
  slug: end-close-relays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-close/openapi/end-close-relays-api-openapi.yml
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
  domain: endclose.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 08:37:05 2027 GMT
  host: www.endclose.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 21:12:23 2027 GMT
  host: endclose.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 23:09:28 2027 GMT
  host: api.endclose.com
  hsts: false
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
name: End Close Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for End Close, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: End Close
provider_slug: end-close
slug: end-close-domain-security
source_filename: end-close-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.endclose.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 08:37:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: endclose.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:12:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.endclose.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:09:28 2027 GMT\n  hsts: false\ndomains:\n- domain: endclose.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/end-close/security/end-close-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Reconciliation
- Payments
- Financial Operations
- Accounting
- Banking
- Data Integration
- Webhook
- Fintech
---
