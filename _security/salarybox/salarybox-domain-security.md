---
api_specs:
- filename: salarybox-attendance-api-openapi.yml
  format: yaml
  label: SalaryBox Attendance API
  slug: salarybox-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-attendance-api-openapi.yml
- filename: salarybox-billing-api-openapi.yml
  format: yaml
  label: SalaryBox Billing API
  slug: salarybox-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-billing-api-openapi.yml
- filename: salarybox-company-api-openapi.yml
  format: yaml
  label: SalaryBox Company API
  slug: salarybox-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-company-api-openapi.yml
- filename: salarybox-crm-api-openapi.yml
  format: yaml
  label: SalaryBox CRM API
  slug: salarybox-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-crm-api-openapi.yml
- filename: salarybox-leave-api-openapi.yml
  format: yaml
  label: SalaryBox Leave API
  slug: salarybox-leave-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-leave-api-openapi.yml
- filename: salarybox-location-api-openapi.yml
  format: yaml
  label: SalaryBox Location API
  slug: salarybox-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-location-api-openapi.yml
- filename: salarybox-payroll-api-openapi.yml
  format: yaml
  label: SalaryBox Payroll API
  slug: salarybox-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-payroll-api-openapi.yml
- filename: salarybox-staff-api-openapi.yml
  format: yaml
  label: SalaryBox Staff API
  slug: salarybox-staff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-staff-api-openapi.yml
- filename: salarybox-staffverification-api-openapi.yml
  format: yaml
  label: SalaryBox Staff Verification API
  slug: salarybox-staffverification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salarybox/openapi/salarybox-staffverification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: salarybox.in
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 29 08:50:16 2027 GMT
  host: salarybox.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SalaryBox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SalaryBox, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SalaryBox
provider_slug: salarybox
slug: salarybox-domain-security
source_filename: salarybox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: salarybox.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 08:50:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: salarybox.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salarybox/security/salarybox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payroll
- Attendance
- Human Resources
- Workforce Management
- India
- Leave Management
---
