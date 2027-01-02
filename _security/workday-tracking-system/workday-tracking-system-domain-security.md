---
api_specs:
- filename: workday-tracking-system-accruals-api-openapi.yml
  format: yaml
  label: Workday Tracking System Accruals API
  slug: workday-tracking-system-accruals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-accruals-api-openapi.yml
- filename: workday-tracking-system-balances-api-openapi.yml
  format: yaml
  label: Workday Tracking System Balances API
  slug: workday-tracking-system-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-balances-api-openapi.yml
- filename: workday-tracking-system-labor-demand-api-openapi.yml
  format: yaml
  label: Workday Tracking System Labor Demand API
  slug: workday-tracking-system-labor-demand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-labor-demand-api-openapi.yml
- filename: workday-tracking-system-leave-of-absence-api-openapi.yml
  format: yaml
  label: Workday Tracking System Leave of Absence API
  slug: workday-tracking-system-leave-of-absence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-leave-of-absence-api-openapi.yml
- filename: workday-tracking-system-scheduling-organizations-api-openapi.yml
  format: yaml
  label: Workday Tracking System Scheduling Organizations API
  slug: workday-tracking-system-scheduling-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-scheduling-organizations-api-openapi.yml
- filename: workday-tracking-system-shifts-api-openapi.yml
  format: yaml
  label: Workday Tracking System Shifts API
  slug: workday-tracking-system-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-shifts-api-openapi.yml
- filename: workday-tracking-system-time-blocks-api-openapi.yml
  format: yaml
  label: Workday Tracking System Time Blocks API
  slug: workday-tracking-system-time-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-time-blocks-api-openapi.yml
- filename: workday-tracking-system-time-clock-events-api-openapi.yml
  format: yaml
  label: Workday Tracking System Time Clock Events API
  slug: workday-tracking-system-time-clock-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-time-clock-events-api-openapi.yml
- filename: workday-tracking-system-time-off-api-openapi.yml
  format: yaml
  label: Workday Tracking System Time Off API
  slug: workday-tracking-system-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-time-off-api-openapi.yml
- filename: workday-tracking-system-time-requests-api-openapi.yml
  format: yaml
  label: Workday Tracking System Time Requests API
  slug: workday-tracking-system-time-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-time-requests-api-openapi.yml
- filename: workday-tracking-system-timesheets-api-openapi.yml
  format: yaml
  label: Workday Tracking System Timesheets API
  slug: workday-tracking-system-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-timesheets-api-openapi.yml
- filename: workday-tracking-system-work-schedules-api-openapi.yml
  format: yaml
  label: Workday Tracking System Work Schedules API
  slug: workday-tracking-system-work-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-work-schedules-api-openapi.yml
- filename: workday-tracking-system-worker-preferences-api-openapi.yml
  format: yaml
  label: Workday Tracking System Worker Preferences API
  slug: workday-tracking-system-worker-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-tracking-system/openapi/workday-tracking-system-worker-preferences-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workday.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
  - stripe
  - twilio
  - webex
hosts:
- cert_expires: Feb 23 19:54:21 2027 GMT
  host: workday.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 04:12:15 2027 GMT
  host: developer.workday.com
  hsts: true
  hsts_max_age: 15638400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.workday.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Workday Tracking System Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workday Tracking System, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Workday Tracking System
provider_slug: workday-tracking-system
slug: workday-tracking-system-domain-security
source_filename: workday-tracking-system-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 19:54:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.workday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:12:15 2027 GMT\n  hsts: true\n  hsts_max_age: 15638400\n- host: www.workday.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: workday.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n\
  \  - notion\n  - openai\n  - slack\n  - stripe\n  - twilio\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workday-tracking-system/security/workday-tracking-system-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Absence Management
- Attendance
- Enterprise
- HCM
- Payroll
- Scheduling
- Time Tracking
- Timesheets
- Workforce Management
---
