---
api_specs:
- filename: sesame-hr-absences-and-leave-api-openapi.yml
  format: yaml
  label: Sesame HR Absences and Leave API
  slug: sesame-hr-absences-and-leave-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sesame-hr/openapi/sesame-hr-absences-and-leave-api-openapi.yml
- filename: sesame-hr-departments-and-org-api-openapi.yml
  format: yaml
  label: Sesame HR Departments and Org API
  slug: sesame-hr-departments-and-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sesame-hr/openapi/sesame-hr-departments-and-org-api-openapi.yml
- filename: sesame-hr-employees-api-openapi.yml
  format: yaml
  label: Sesame HR Employees API
  slug: sesame-hr-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sesame-hr/openapi/sesame-hr-employees-api-openapi.yml
- filename: sesame-hr-meta-api-openapi.yml
  format: yaml
  label: Sesame HR Meta API
  slug: sesame-hr-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sesame-hr/openapi/sesame-hr-meta-api-openapi.yml
- filename: sesame-hr-scheduling-api-openapi.yml
  format: yaml
  label: Sesame HR Scheduling API
  slug: sesame-hr-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sesame-hr/openapi/sesame-hr-scheduling-api-openapi.yml
- filename: sesame-hr-time-tracking-api-openapi.yml
  format: yaml
  label: Sesame HR Time Tracking API
  slug: sesame-hr-time-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sesame-hr/openapi/sesame-hr-time-tracking-api-openapi.yml
- filename: sesame-hr-webhooks-api-openapi.yml
  format: yaml
  label: Sesame HR Webhooks API
  slug: sesame-hr-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sesame-hr/openapi/sesame-hr-webhooks-api-openapi.yml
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
  domain: sesamehr.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sesametime.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: May 13 10:59:51 2027 GMT
  host: www.sesamehr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 00:21:39 2027 GMT
  host: apidocs.sesametime.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  4 09:18:47 2027 GMT
  host: api-eu1.sesametime.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sesame HR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sesame HR, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sesame HR
provider_slug: sesame-hr
slug: sesame-hr-domain-security
source_filename: sesame-hr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sesamehr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 10:59:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.sesametime.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:21:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-eu1.sesametime.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 09:18:47 2027 GMT\n  hsts: false\ndomains:\n- domain: sesamehr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: sesametime.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sesame-hr/security/sesame-hr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- HRIS
- Time Tracking
- Workforce Management
- Employee Management
- Attendance
- Absence Management
- Scheduling
- Payroll
---
