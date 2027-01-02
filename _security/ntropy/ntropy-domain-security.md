---
api_specs:
- filename: ntropy-account-holder-api-openapi.yml
  format: yaml
  label: Ntropy Account Holder API
  slug: ntropy-account-holder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-account-holder-api-openapi.yml
- filename: ntropy-bank-statements-api-openapi.yml
  format: yaml
  label: Ntropy Bank statements API
  slug: ntropy-bank-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-bank-statements-api-openapi.yml
- filename: ntropy-batches-api-openapi.yml
  format: yaml
  label: Ntropy Batches API
  slug: ntropy-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-batches-api-openapi.yml
- filename: ntropy-categories-api-openapi.yml
  format: yaml
  label: Ntropy Categories API
  slug: ntropy-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-categories-api-openapi.yml
- filename: ntropy-enrichment-api-openapi.yml
  format: yaml
  label: Ntropy Enrichment API
  slug: ntropy-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-enrichment-api-openapi.yml
- filename: ntropy-entities-api-openapi.yml
  format: yaml
  label: Ntropy Entities API
  slug: ntropy-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-entities-api-openapi.yml
- filename: ntropy-labels-api-openapi.yml
  format: yaml
  label: Ntropy Labels API
  slug: ntropy-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-labels-api-openapi.yml
- filename: ntropy-misc-api-openapi.yml
  format: yaml
  label: Ntropy Misc API
  slug: ntropy-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-misc-api-openapi.yml
- filename: ntropy-personalization-api-openapi.yml
  format: yaml
  label: Ntropy Personalization API
  slug: ntropy-personalization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-personalization-api-openapi.yml
- filename: ntropy-recurrence-api-openapi.yml
  format: yaml
  label: Ntropy Recurrence API
  slug: ntropy-recurrence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-recurrence-api-openapi.yml
- filename: ntropy-reporting-api-openapi.yml
  format: yaml
  label: Ntropy Reporting API
  slug: ntropy-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-reporting-api-openapi.yml
- filename: ntropy-reports-api-openapi.yml
  format: yaml
  label: Ntropy Reports API
  slug: ntropy-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-reports-api-openapi.yml
- filename: ntropy-transactions-api-openapi.yml
  format: yaml
  label: Ntropy Transactions API
  slug: ntropy-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-transactions-api-openapi.yml
- filename: ntropy-webhooks-api-openapi.yml
  format: yaml
  label: Ntropy Webhooks API
  slug: ntropy-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-webhooks-api-openapi.yml
- filename: ntropy-account-holders-api-openapi.yml
  format: yaml
  label: Ntropy Account Holders API
  slug: ntropy-account-holders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntropy/openapi/ntropy-account-holders-api-openapi.yml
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
  domain: ntropy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 09:41:53 2027 GMT
  host: ntropy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 14:24:35 2027 GMT
  host: docs.ntropy.com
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
- cert_expires: Feb 26 12:08:30 2027 GMT
  host: api.ntropy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ntropy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ntropy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ntropy
provider_slug: ntropy
slug: ntropy-domain-security
source_filename: ntropy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ntropy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 09:41:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.ntropy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:24:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ntropy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 12:08:30 2027 GMT\n  hsts: null\ndomains:\n- domain: ntropy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ntropy/security/ntropy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Transaction Enrichment
- Financial Data
- Data Enrichment
- Bank Statements
- Categorization
- Underwriting
---
