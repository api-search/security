---
api_specs:
- filename: hakuna-absences-api-openapi.yml
  format: yaml
  label: Hakuna Absences API
  slug: hakuna-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hakuna/openapi/hakuna-absences-api-openapi.yml
- filename: hakuna-company-api-openapi.yml
  format: yaml
  label: Hakuna Company API
  slug: hakuna-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hakuna/openapi/hakuna-company-api-openapi.yml
- filename: hakuna-management-api-openapi.yml
  format: yaml
  label: Hakuna Management API
  slug: hakuna-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hakuna/openapi/hakuna-management-api-openapi.yml
- filename: hakuna-organization-api-openapi.yml
  format: yaml
  label: Hakuna Organization API
  slug: hakuna-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hakuna/openapi/hakuna-organization-api-openapi.yml
- filename: hakuna-overview-api-openapi.yml
  format: yaml
  label: Hakuna Overview API
  slug: hakuna-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hakuna/openapi/hakuna-overview-api-openapi.yml
- filename: hakuna-projects-api-openapi.yml
  format: yaml
  label: Hakuna Projects API
  slug: hakuna-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hakuna/openapi/hakuna-projects-api-openapi.yml
- filename: hakuna-tasks-api-openapi.yml
  format: yaml
  label: Hakuna Tasks API
  slug: hakuna-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hakuna/openapi/hakuna-tasks-api-openapi.yml
- filename: hakuna-time-entries-api-openapi.yml
  format: yaml
  label: Hakuna Time Entries API
  slug: hakuna-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hakuna/openapi/hakuna-time-entries-api-openapi.yml
- filename: hakuna-timer-api-openapi.yml
  format: yaml
  label: Hakuna Timer API
  slug: hakuna-timer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hakuna/openapi/hakuna-timer-api-openapi.yml
- filename: hakuna-users-api-openapi.yml
  format: yaml
  label: Hakuna Users API
  slug: hakuna-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hakuna/openapi/hakuna-users-api-openapi.yml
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
  domain: hakuna.ch
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: www.hakuna.ch
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: app.hakuna.ch
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hakuna Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hakuna, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hakuna
provider_slug: hakuna
slug: hakuna-domain-security
source_filename: hakuna-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hakuna.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: false\n- host: app.hakuna.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hakuna.ch\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hakuna/security/hakuna-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Time Tracking
- Human Resources
- Workforce Management
- Absence Management
- Project Tracking
- Software-as-a-Service
- Switzerland
- Small Business
---
