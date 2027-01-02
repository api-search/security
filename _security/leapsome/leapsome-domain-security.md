---
api_specs:
- filename: leapsome-absences-api-openapi.yml
  format: yaml
  label: Leapsome Absences API
  slug: leapsome-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-absences-api-openapi.yml
- filename: leapsome-auth-api-openapi.yml
  format: yaml
  label: Leapsome Auth API
  slug: leapsome-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-auth-api-openapi.yml
- filename: leapsome-documents-api-openapi.yml
  format: yaml
  label: Leapsome Documents API
  slug: leapsome-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-documents-api-openapi.yml
- filename: leapsome-feedback-api-openapi.yml
  format: yaml
  label: Leapsome Feedback API
  slug: leapsome-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-feedback-api-openapi.yml
- filename: leapsome-goals-api-openapi.yml
  format: yaml
  label: Leapsome Goals API
  slug: leapsome-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-goals-api-openapi.yml
- filename: leapsome-groups-api-openapi.yml
  format: yaml
  label: Leapsome Groups API
  slug: leapsome-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-groups-api-openapi.yml
- filename: leapsome-leapsome-api-api-openapi.yml
  format: yaml
  label: Leapsome API
  slug: leapsome-leapsome-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-leapsome-api-api-openapi.yml
- filename: leapsome-payroll-api-openapi.yml
  format: yaml
  label: Leapsome Payroll API
  slug: leapsome-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-payroll-api-openapi.yml
- filename: leapsome-reviews-api-openapi.yml
  format: yaml
  label: Leapsome Reviews API
  slug: leapsome-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-reviews-api-openapi.yml
- filename: leapsome-schemas-api-openapi.yml
  format: yaml
  label: Leapsome Schemas API
  slug: leapsome-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-schemas-api-openapi.yml
- filename: leapsome-users-api-openapi.yml
  format: yaml
  label: Leapsome Users API
  slug: leapsome-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-users-api-openapi.yml
- filename: leapsome-worklocations-api-openapi.yml
  format: yaml
  label: Leapsome Work Locations API
  slug: leapsome-worklocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-worklocations-api-openapi.yml
- filename: leapsome-access-roles-api-openapi.yml
  format: yaml
  label: Leapsome Access Roles API
  slug: leapsome-access-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-access-roles-api-openapi.yml
- filename: leapsome-time-tracking-api-openapi.yml
  format: yaml
  label: Leapsome Time Tracking API
  slug: leapsome-time-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapsome/openapi/leapsome-time-tracking-api-openapi.yml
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
  domain: leapsome.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - miro
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Jun 21 05:18:08 2027 GMT
  host: www.leapsome.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 23:42:15 2027 GMT
  host: help.leapsome.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: api.leapsome.com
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
name: Leapsome Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Leapsome, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Leapsome
provider_slug: leapsome
slug: leapsome-domain-security
source_filename: leapsome-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.leapsome.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 05:18:08 2027 GMT\n  hsts: false\n- host: help.leapsome.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:42:15 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: api.leapsome.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: leapsome.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leapsome/security/leapsome-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- People Enablement
- Performance Management
- OKRs
- Goals
- Engagement Surveys
- HRIS
- SCIM
- Employee Development
- 1:1 Meetings
- Learning
---
