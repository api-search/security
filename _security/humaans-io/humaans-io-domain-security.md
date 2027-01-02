---
api_specs:
- filename: humaans-io-audit-events-api-openapi.yml
  format: yaml
  label: Humaans Audit Events API
  slug: humaans-io-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-audit-events-api-openapi.yml
- filename: humaans-io-bank-accounts-api-openapi.yml
  format: yaml
  label: Humaans Bank Accounts API
  slug: humaans-io-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-bank-accounts-api-openapi.yml
- filename: humaans-io-companies-api-openapi.yml
  format: yaml
  label: Humaans Companies API
  slug: humaans-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-companies-api-openapi.yml
- filename: humaans-io-compensations-api-openapi.yml
  format: yaml
  label: Humaans Compensations API
  slug: humaans-io-compensations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-compensations-api-openapi.yml
- filename: humaans-io-custom-fields-api-openapi.yml
  format: yaml
  label: Humaans Custom Fields API
  slug: humaans-io-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-custom-fields-api-openapi.yml
- filename: humaans-io-documents-api-openapi.yml
  format: yaml
  label: Humaans Documents API
  slug: humaans-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-documents-api-openapi.yml
- filename: humaans-io-equipment-api-openapi.yml
  format: yaml
  label: Humaans Equipment API
  slug: humaans-io-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-equipment-api-openapi.yml
- filename: humaans-io-job-roles-api-openapi.yml
  format: yaml
  label: Humaans Job Roles API
  slug: humaans-io-job-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-job-roles-api-openapi.yml
- filename: humaans-io-locations-api-openapi.yml
  format: yaml
  label: Humaans Locations API
  slug: humaans-io-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-locations-api-openapi.yml
- filename: humaans-io-people-api-openapi.yml
  format: yaml
  label: Humaans People API
  slug: humaans-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-people-api-openapi.yml
- filename: humaans-io-performance-api-openapi.yml
  format: yaml
  label: Humaans Performance API
  slug: humaans-io-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-performance-api-openapi.yml
- filename: humaans-io-time-away-api-openapi.yml
  format: yaml
  label: Humaans Time Away API
  slug: humaans-io-time-away-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-time-away-api-openapi.yml
- filename: humaans-io-timesheet-api-openapi.yml
  format: yaml
  label: Humaans Timesheet API
  slug: humaans-io-timesheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-timesheet-api-openapi.yml
- filename: humaans-io-webhooks-api-openapi.yml
  format: yaml
  label: Humaans Webhooks API
  slug: humaans-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-webhooks-api-openapi.yml
- filename: humaans-io-working-patterns-api-openapi.yml
  format: yaml
  label: Humaans Working Patterns API
  slug: humaans-io-working-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humaans-io/openapi/humaans-io-working-patterns-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: humaans.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 23 23:13:48 2027 GMT
  host: humaans.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 16:13:43 2027 GMT
  host: docs.humaans.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 15 14:46:16 2027 GMT
  host: app.humaans.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Humaans Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Humaans, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Humaans
provider_slug: humaans-io
slug: humaans-io-domain-security
source_filename: humaans-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: humaans.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:13:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.humaans.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 16:13:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.humaans.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 14:46:16 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: humaans.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humaans-io/security/humaans-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- HRIS
- People Operations
- People Analytics
- Onboarding
- Offboarding
- Performance Management
- Time Off
- Compensation
- Workflow Automation
- AI Companion
- AI Agents
- United Kingdom
- London
---
