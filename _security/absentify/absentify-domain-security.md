---
api_specs:
- filename: absentify-absences-api-openapi.yml
  format: yaml
  label: Absentify Absences API
  slug: absentify-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-absences-api-openapi.yml
- filename: absentify-departments-api-openapi.yml
  format: yaml
  label: Absentify Departments API
  slug: absentify-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-departments-api-openapi.yml
- filename: absentify-leave-types-api-openapi.yml
  format: yaml
  label: Absentify Leave types API
  slug: absentify-leave-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-leave-types-api-openapi.yml
- filename: absentify-members-api-openapi.yml
  format: yaml
  label: Absentify Members API
  slug: absentify-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-members-api-openapi.yml
- filename: absentify-public-holidays-api-openapi.yml
  format: yaml
  label: Absentify Public holidays API
  slug: absentify-public-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-public-holidays-api-openapi.yml
- filename: absentify-requests-api-openapi.yml
  format: yaml
  label: Absentify Requests API
  slug: absentify-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-requests-api-openapi.yml
- filename: absentify-workspace-api-openapi.yml
  format: yaml
  label: Absentify Workspace API
  slug: absentify-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-workspace-api-openapi.yml
- filename: absentify-allowance-management-api-openapi.yml
  format: yaml
  label: Absentify Allowance Management API
  slug: absentify-allowance-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-allowance-management-api-openapi.yml
- filename: absentify-exports-api-openapi.yml
  format: yaml
  label: Absentify Exports API
  slug: absentify-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-exports-api-openapi.yml
- filename: absentify-out-of-office-api-openapi.yml
  format: yaml
  label: Absentify Out of office API
  slug: absentify-out-of-office-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-out-of-office-api-openapi.yml
- filename: absentify-overtime-api-openapi.yml
  format: yaml
  label: Absentify Overtime API
  slug: absentify-overtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-overtime-api-openapi.yml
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
  domain: absentify.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 00:03:50 2027 GMT
  host: www.absentify.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 11:46:10 2027 GMT
  host: absentify.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: api.absentify.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Absentify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Absentify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Absentify
provider_slug: absentify
slug: absentify-domain-security
source_filename: absentify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.absentify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:03:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: absentify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 11:46:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.absentify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: absentify.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/absentify/security/absentify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Absence Management
- Human Resources
- Leave Management
- Microsoft Teams
---
