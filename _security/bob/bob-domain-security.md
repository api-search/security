---
api_specs:
- filename: bob-attendance-api-openapi.yml
  format: yaml
  label: HiBob Attendance API
  slug: bob-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-attendance-api-openapi.yml
- filename: bob-documents-api-openapi.yml
  format: yaml
  label: HiBob Documents API
  slug: bob-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-documents-api-openapi.yml
- filename: bob-employee-tables-api-openapi.yml
  format: yaml
  label: HiBob Employee Tables API
  slug: bob-employee-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-employee-tables-api-openapi.yml
- filename: bob-goals-api-openapi.yml
  format: yaml
  label: HiBob Goals API
  slug: bob-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-goals-api-openapi.yml
- filename: bob-hiring-api-openapi.yml
  format: yaml
  label: HiBob Hiring API
  slug: bob-hiring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-hiring-api-openapi.yml
- filename: bob-learning-api-openapi.yml
  format: yaml
  label: HiBob Learning API
  slug: bob-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-learning-api-openapi.yml
- filename: bob-people-api-openapi.yml
  format: yaml
  label: HiBob People API
  slug: bob-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-people-api-openapi.yml
- filename: bob-projects-api-openapi.yml
  format: yaml
  label: HiBob Projects API
  slug: bob-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-projects-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: hibob.com
  spf: true
hosts:
- cert_expires: Apr 25 11:34:47 2027 GMT
  host: www.hibob.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 30 07:50:30 2027 GMT
  host: apidocs.hibob.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 10 11:14:01 2027 GMT
  host: api.hibob.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HiBob Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HiBob, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HiBob
provider_slug: bob
slug: bob-domain-security
source_filename: bob-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hibob.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 11:34:47 2027 GMT\n  hsts: null\n- host: apidocs.hibob.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 07:50:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hibob.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 11:14:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hibob.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bob/security/bob-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- HRIS
- Employee Management
- Time Off
- Attendance
- Payroll
- Workforce Planning
- Onboarding
- Goals
- OKRs
---
