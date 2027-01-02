---
api_specs:
- filename: ukg-accruals-api-openapi.yml
  format: yaml
  label: UKG Accruals API
  slug: ukg-accruals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukg/openapi/ukg-accruals-api-openapi.yml
- filename: ukg-benefits-api-openapi.yml
  format: yaml
  label: UKG Benefits API
  slug: ukg-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukg/openapi/ukg-benefits-api-openapi.yml
- filename: ukg-organization-api-openapi.yml
  format: yaml
  label: UKG Organization API
  slug: ukg-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukg/openapi/ukg-organization-api-openapi.yml
- filename: ukg-payroll-api-openapi.yml
  format: yaml
  label: UKG Payroll API
  slug: ukg-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukg/openapi/ukg-payroll-api-openapi.yml
- filename: ukg-personnel-actions-api-openapi.yml
  format: yaml
  label: UKG Personnel Actions API
  slug: ukg-personnel-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukg/openapi/ukg-personnel-actions-api-openapi.yml
- filename: ukg-scheduling-api-openapi.yml
  format: yaml
  label: UKG Scheduling API
  slug: ukg-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukg/openapi/ukg-scheduling-api-openapi.yml
- filename: ukg-timekeeping-api-openapi.yml
  format: yaml
  label: UKG Timekeeping API
  slug: ukg-timekeeping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukg/openapi/ukg-timekeeping-api-openapi.yml
- filename: ukg-employees-api-openapi.yml
  format: yaml
  label: UKG Employees API
  slug: ukg-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukg/openapi/ukg-employees-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: ukg.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: people-doc.com
  spf: true
hosts:
- cert_expires: Feb  6 03:08:50 2027 GMT
  host: www.ukg.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:40:24 2027 GMT
  host: developer.ukg.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  7 07:18:08 2027 GMT
  host: doc.people-doc.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UKG Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UKG, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: UKG
provider_slug: ukg
slug: ukg-domain-security
source_filename: ukg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ukg.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 03:08:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.ukg.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:40:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: doc.people-doc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 07:18:08 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: ukg.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n- domain: people-doc.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ukg/security/ukg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- HCM
- Workforce Management
- Human Resources
- Payroll
- Time and Attendance
- Benefits
- Scheduling
- Employee Benefits
---
