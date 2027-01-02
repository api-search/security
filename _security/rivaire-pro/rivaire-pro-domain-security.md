---
api_specs:
- filename: rivaire-pro-account-api-openapi.yml
  format: yaml
  label: Rivaire Account API
  slug: rivaire-pro-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-account-api-openapi.yml
- filename: rivaire-pro-categories-api-openapi.yml
  format: yaml
  label: Rivaire Categories API
  slug: rivaire-pro-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-categories-api-openapi.yml
- filename: rivaire-pro-drafts-api-openapi.yml
  format: yaml
  label: Rivaire Drafts API
  slug: rivaire-pro-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-drafts-api-openapi.yml
- filename: rivaire-pro-insights-api-openapi.yml
  format: yaml
  label: Rivaire Insights API
  slug: rivaire-pro-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-insights-api-openapi.yml
- filename: rivaire-pro-planned-transactions-api-openapi.yml
  format: yaml
  label: Rivaire Planned transactions API
  slug: rivaire-pro-planned-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-planned-transactions-api-openapi.yml
- filename: rivaire-pro-recently-deleted-api-openapi.yml
  format: yaml
  label: Rivaire Recently deleted API
  slug: rivaire-pro-recently-deleted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-recently-deleted-api-openapi.yml
- filename: rivaire-pro-recurring-series-api-openapi.yml
  format: yaml
  label: Rivaire Recurring series API
  slug: rivaire-pro-recurring-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-recurring-series-api-openapi.yml
- filename: rivaire-pro-tags-api-openapi.yml
  format: yaml
  label: Rivaire Tags API
  slug: rivaire-pro-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-tags-api-openapi.yml
- filename: rivaire-pro-transactions-api-openapi.yml
  format: yaml
  label: Rivaire Transactions API
  slug: rivaire-pro-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-transactions-api-openapi.yml
- filename: rivaire-pro-wallets-api-openapi.yml
  format: yaml
  label: Rivaire Wallets API
  slug: rivaire-pro-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-wallets-api-openapi.yml
- filename: rivaire-pro-workspaces-api-openapi.yml
  format: yaml
  label: Rivaire Workspaces API
  slug: rivaire-pro-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rivaire.pro
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 19:40:10 2027 GMT
  host: rivaire.pro
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 21 19:40:10 2027 GMT
  host: api.rivaire.pro
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rivaire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rivaire, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rivaire
provider_slug: rivaire-pro
slug: rivaire-pro-domain-security
source_filename: rivaire-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rivaire.pro\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:40:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rivaire.pro\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:40:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rivaire.pro\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rivaire-pro/security/rivaire-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Personal Finance
- Budgeting
- Privacy
- Encryption
- Company
---
