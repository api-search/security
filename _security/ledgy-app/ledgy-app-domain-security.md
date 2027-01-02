---
api_specs:
- filename: ledgy-app-accounts-api-openapi.yml
  format: yaml
  label: Ledgy Accounts API
  slug: ledgy-app-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgy-app/openapi/ledgy-app-accounts-api-openapi.yml
- filename: ledgy-app-budgets-api-openapi.yml
  format: yaml
  label: Ledgy Budgets API
  slug: ledgy-app-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgy-app/openapi/ledgy-app-budgets-api-openapi.yml
- filename: ledgy-app-categories-api-openapi.yml
  format: yaml
  label: Ledgy Categories API
  slug: ledgy-app-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgy-app/openapi/ledgy-app-categories-api-openapi.yml
- filename: ledgy-app-groupmembers-api-openapi.yml
  format: yaml
  label: Ledgy Group Members API
  slug: ledgy-app-groupmembers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgy-app/openapi/ledgy-app-groupmembers-api-openapi.yml
- filename: ledgy-app-groups-api-openapi.yml
  format: yaml
  label: Ledgy Groups API
  slug: ledgy-app-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgy-app/openapi/ledgy-app-groups-api-openapi.yml
- filename: ledgy-app-icons-api-openapi.yml
  format: yaml
  label: Ledgy Icons API
  slug: ledgy-app-icons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgy-app/openapi/ledgy-app-icons-api-openapi.yml
- filename: ledgy-app-recurringtransactions-api-openapi.yml
  format: yaml
  label: Ledgy Recurring Transactions API
  slug: ledgy-app-recurringtransactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgy-app/openapi/ledgy-app-recurringtransactions-api-openapi.yml
- filename: ledgy-app-reports-api-openapi.yml
  format: yaml
  label: Ledgy Reports API
  slug: ledgy-app-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgy-app/openapi/ledgy-app-reports-api-openapi.yml
- filename: ledgy-app-settlements-api-openapi.yml
  format: yaml
  label: Ledgy Settlements API
  slug: ledgy-app-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgy-app/openapi/ledgy-app-settlements-api-openapi.yml
- filename: ledgy-app-transactions-api-openapi.yml
  format: yaml
  label: Ledgy Transactions API
  slug: ledgy-app-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgy-app/openapi/ledgy-app-transactions-api-openapi.yml
- filename: ledgy-app-user-settings-api-openapi.yml
  format: yaml
  label: Ledgy User Settings API
  slug: ledgy-app-user-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgy-app/openapi/ledgy-app-user-settings-api-openapi.yml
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
  domain: ledgy.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  5 21:22:49 2027 GMT
  host: ledgy.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ledgy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ledgy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ledgy
provider_slug: ledgy-app
slug: ledgy-app-domain-security
source_filename: ledgy-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ledgy.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 21:22:49 2027 GMT\n  hsts: false\ndomains:\n- domain: ledgy.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ledgy-app/security/ledgy-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Expense Tracking
- iOS
- Artificial Intelligence
- Multi-Currency
---
