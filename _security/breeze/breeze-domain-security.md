---
api_specs:
- filename: breeze-admin-api-openapi.yml
  format: yaml
  label: Breeze Admin API
  slug: breeze-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-admin-api-openapi.yml
- filename: breeze-deposits-api-openapi.yml
  format: yaml
  label: Breeze Deposits API
  slug: breeze-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-deposits-api-openapi.yml
- filename: breeze-fund-api-openapi.yml
  format: yaml
  label: Breeze Fund API
  slug: breeze-fund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-fund-api-openapi.yml
- filename: breeze-funds-api-openapi.yml
  format: yaml
  label: Breeze Funds API
  slug: breeze-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-funds-api-openapi.yml
- filename: breeze-global-config-api-openapi.yml
  format: yaml
  label: Breeze Global Config API
  slug: breeze-global-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-global-config-api-openapi.yml
- filename: breeze-organization-api-keys-api-openapi.yml
  format: yaml
  label: Breeze Organization API Keys API
  slug: breeze-organization-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-organization-api-keys-api-openapi.yml
- filename: breeze-organization-api-openapi.yml
  format: yaml
  label: Breeze Organization API
  slug: breeze-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-organization-api-openapi.yml
- filename: breeze-organization-funds-api-openapi.yml
  format: yaml
  label: Breeze Organization Funds API
  slug: breeze-organization-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-organization-funds-api-openapi.yml
- filename: breeze-organization-settings-api-openapi.yml
  format: yaml
  label: Breeze Organization Settings API
  slug: breeze-organization-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-organization-settings-api-openapi.yml
- filename: breeze-selective-yield-sources-api-openapi.yml
  format: yaml
  label: Breeze Selective Yield Sources API
  slug: breeze-selective-yield-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-selective-yield-sources-api-openapi.yml
- filename: breeze-strategies-api-openapi.yml
  format: yaml
  label: Breeze Strategies API
  slug: breeze-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-strategies-api-openapi.yml
- filename: breeze-strategy-api-openapi.yml
  format: yaml
  label: Breeze Strategy API
  slug: breeze-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-strategy-api-openapi.yml
- filename: breeze-user-data-api-openapi.yml
  format: yaml
  label: Breeze User Data API
  slug: breeze-user-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-user-data-api-openapi.yml
- filename: breeze-withdrawals-api-openapi.yml
  format: yaml
  label: Breeze Withdrawals API
  slug: breeze-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-withdrawals-api-openapi.yml
- filename: breeze-yield-sources-api-openapi.yml
  format: yaml
  label: Breeze Yield Sources API
  slug: breeze-yield-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze/openapi/breeze-yield-sources-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: breeze.baby
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 13:55:49 2027 GMT
  host: www.breeze.baby
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 02:55:20 2027 GMT
  host: docs.breeze.baby
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 03:47:44 2027 GMT
  host: api.breeze.baby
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
name: Breeze Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Breeze, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Breeze
provider_slug: breeze
slug: breeze-domain-security
source_filename: breeze-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.breeze.baby\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:55:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.breeze.baby\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:55:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.breeze.baby\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:47:44 2027 GMT\n  hsts: null\ndomains:\n- domain: breeze.baby\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/breeze/security/breeze-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Web3
- Solana
- Yield
- DeFi
- Payments
- Blockchain
- AI Agents
- Cryptocurrency
---
