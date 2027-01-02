---
api_specs:
- filename: kolayik-approval-process-api-openapi.yml
  format: yaml
  label: KolayIK Approval Process API
  slug: kolayik-approval-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kolayik/openapi/kolayik-approval-process-api-openapi.yml
- filename: kolayik-calendar-api-openapi.yml
  format: yaml
  label: KolayIK Calendar API
  slug: kolayik-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kolayik/openapi/kolayik-calendar-api-openapi.yml
- filename: kolayik-expense-api-openapi.yml
  format: yaml
  label: KolayIK Expense API
  slug: kolayik-expense-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kolayik/openapi/kolayik-expense-api-openapi.yml
- filename: kolayik-leave-api-openapi.yml
  format: yaml
  label: KolayIK Leave API
  slug: kolayik-leave-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kolayik/openapi/kolayik-leave-api-openapi.yml
- filename: kolayik-payroll-api-openapi.yml
  format: yaml
  label: KolayIK Payroll API
  slug: kolayik-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kolayik/openapi/kolayik-payroll-api-openapi.yml
- filename: kolayik-person-api-openapi.yml
  format: yaml
  label: KolayIK Person API
  slug: kolayik-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kolayik/openapi/kolayik-person-api-openapi.yml
- filename: kolayik-profile-api-openapi.yml
  format: yaml
  label: KolayIK Profile API
  slug: kolayik-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kolayik/openapi/kolayik-profile-api-openapi.yml
- filename: kolayik-timelog-api-openapi.yml
  format: yaml
  label: KolayIK Timelog API
  slug: kolayik-timelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kolayik/openapi/kolayik-timelog-api-openapi.yml
- filename: kolayik-training-api-openapi.yml
  format: yaml
  label: KolayIK Training API
  slug: kolayik-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kolayik/openapi/kolayik-training-api-openapi.yml
- filename: kolayik-transaction-api-openapi.yml
  format: yaml
  label: KolayIK Transaction API
  slug: kolayik-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kolayik/openapi/kolayik-transaction-api-openapi.yml
- filename: kolayik-unit-api-openapi.yml
  format: yaml
  label: KolayIK Unit API
  slug: kolayik-unit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kolayik/openapi/kolayik-unit-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kolayik.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - postman
hosts:
- cert_expires: Jan 22 08:21:37 2027 GMT
  host: kolayik.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 12:01:43 2027 GMT
  host: apidocs.kolayik.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 18:52:42 2027 GMT
  host: api.kolayik.com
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
name: KolayIK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KolayIK, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: KolayIK
provider_slug: kolayik
slug: kolayik-domain-security
source_filename: kolayik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kolayik.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 08:21:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.kolayik.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 12:01:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.kolayik.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 18:52:42 2027 GMT\n  hsts: null\ndomains:\n- domain: kolayik.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kolayik/security/kolayik-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Human Resources
- Payroll
- HCM
- Employee Management
- Time and Attendance
- Applicant Tracking
- Software-as-a-Service
- Turkey
---
