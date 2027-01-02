---
api_specs:
- filename: fintable-io-accounts-api-openapi.yml
  format: yaml
  label: Fintable Accounts API
  slug: fintable-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-accounts-api-openapi.yml
- filename: fintable-io-categorizer-api-openapi.yml
  format: yaml
  label: Fintable Categorizer API
  slug: fintable-io-categorizer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-categorizer-api-openapi.yml
- filename: fintable-io-connections-api-openapi.yml
  format: yaml
  label: Fintable Connections API
  slug: fintable-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-connections-api-openapi.yml
- filename: fintable-io-docs-api-openapi.yml
  format: yaml
  label: Fintable Docs API
  slug: fintable-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-docs-api-openapi.yml
- filename: fintable-io-feedback-api-openapi.yml
  format: yaml
  label: Fintable Feedback API
  slug: fintable-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-feedback-api-openapi.yml
- filename: fintable-io-guide-api-openapi.yml
  format: yaml
  label: Fintable Guide API
  slug: fintable-io-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-guide-api-openapi.yml
- filename: fintable-io-institutions-api-openapi.yml
  format: yaml
  label: Fintable Institutions API
  slug: fintable-io-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-institutions-api-openapi.yml
- filename: fintable-io-integrations-api-openapi.yml
  format: yaml
  label: Fintable Integrations API
  slug: fintable-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-integrations-api-openapi.yml
- filename: fintable-io-me-api-openapi.yml
  format: yaml
  label: Fintable Me API
  slug: fintable-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-me-api-openapi.yml
- filename: fintable-io-openapi-json-api-openapi.yml
  format: yaml
  label: Fintable Openapi.json API
  slug: fintable-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-openapi-json-api-openapi.yml
- filename: fintable-io-prices-api-openapi.yml
  format: yaml
  label: Fintable Prices API
  slug: fintable-io-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-prices-api-openapi.yml
- filename: fintable-io-rates-api-openapi.yml
  format: yaml
  label: Fintable Rates API
  slug: fintable-io-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-rates-api-openapi.yml
- filename: fintable-io-sync-api-openapi.yml
  format: yaml
  label: Fintable Sync API
  slug: fintable-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-sync-api-openapi.yml
- filename: fintable-io-transactions-api-openapi.yml
  format: yaml
  label: Fintable Transactions API
  slug: fintable-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-transactions-api-openapi.yml
- filename: fintable-io-workspace-api-openapi.yml
  format: yaml
  label: Fintable Workspace API
  slug: fintable-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-workspace-api-openapi.yml
- filename: fintable-io-workspaces-api-openapi.yml
  format: yaml
  label: Fintable Workspaces API
  slug: fintable-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fintable.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - stripe
hosts:
- cert_expires: Feb  5 03:51:40 2027 GMT
  host: fintable.io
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
name: Fintable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fintable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fintable
provider_slug: fintable-io
slug: fintable-io-domain-security
source_filename: fintable-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fintable.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 03:51:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fintable.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fintable-io/security/fintable-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Personal Finance
- Open Banking
- Bank Data Aggregation
- Spreadsheets
- Transaction
- MCP
- Fintech
---
