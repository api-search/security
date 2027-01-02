---
api_specs:
- filename: workstream-applicants-api-openapi.yml
  format: yaml
  label: Workstream Applicants API
  slug: workstream-applicants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workstream/openapi/workstream-applicants-api-openapi.yml
- filename: workstream-authorization-api-openapi.yml
  format: yaml
  label: Workstream Authorization API
  slug: workstream-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workstream/openapi/workstream-authorization-api-openapi.yml
- filename: workstream-company-roles-api-openapi.yml
  format: yaml
  label: Workstream Company Roles API
  slug: workstream-company-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workstream/openapi/workstream-company-roles-api-openapi.yml
- filename: workstream-company-users-api-openapi.yml
  format: yaml
  label: Workstream Company Users API
  slug: workstream-company-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workstream/openapi/workstream-company-users-api-openapi.yml
- filename: workstream-custom-field-api-openapi.yml
  format: yaml
  label: Workstream Custom Field API
  slug: workstream-custom-field-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workstream/openapi/workstream-custom-field-api-openapi.yml
- filename: workstream-departments-api-openapi.yml
  format: yaml
  label: Workstream Departments API
  slug: workstream-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workstream/openapi/workstream-departments-api-openapi.yml
- filename: workstream-employee-documents-api-openapi.yml
  format: yaml
  label: Workstream Employee Documents API
  slug: workstream-employee-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workstream/openapi/workstream-employee-documents-api-openapi.yml
- filename: workstream-employees-api-openapi.yml
  format: yaml
  label: Workstream Employees API
  slug: workstream-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workstream/openapi/workstream-employees-api-openapi.yml
- filename: workstream-imported-employee-infos-api-openapi.yml
  format: yaml
  label: Workstream Imported Employee Infos API
  slug: workstream-imported-employee-infos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workstream/openapi/workstream-imported-employee-infos-api-openapi.yml
- filename: workstream-locations-api-openapi.yml
  format: yaml
  label: Workstream Locations API
  slug: workstream-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workstream/openapi/workstream-locations-api-openapi.yml
- filename: workstream-positions-api-openapi.yml
  format: yaml
  label: Workstream Positions API
  slug: workstream-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workstream/openapi/workstream-positions-api-openapi.yml
- filename: workstream-team-members-api-openapi.yml
  format: yaml
  label: Workstream Team Members API
  slug: workstream-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workstream/openapi/workstream-team-members-api-openapi.yml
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
  domain: workstream.us
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: workstream.us
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 13:50:35 2027 GMT
  host: docs.workstream.us
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: public-api.workstream.us
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Workstream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workstream, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Workstream
provider_slug: workstream
slug: workstream-domain-security
source_filename: workstream-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workstream.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\n- host: docs.workstream.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 13:50:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public-api.workstream.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: workstream.us\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workstream/security/workstream-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Human Resources
- Hiring
- Payroll
- Onboarding
- Applicant Tracking
- Hourly Workforce
- Restaurant
---
