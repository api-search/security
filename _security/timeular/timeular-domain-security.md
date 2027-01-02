---
api_specs:
- filename: timeular-activities-api-openapi.yml
  format: yaml
  label: Timeular Activities API
  slug: timeular-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeular/openapi/timeular-activities-api-openapi.yml
- filename: timeular-authentication-api-openapi.yml
  format: yaml
  label: Timeular Authentication API
  slug: timeular-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeular/openapi/timeular-authentication-api-openapi.yml
- filename: timeular-current-tracking-api-openapi.yml
  format: yaml
  label: Timeular Current Tracking API
  slug: timeular-current-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeular/openapi/timeular-current-tracking-api-openapi.yml
- filename: timeular-folders-api-openapi.yml
  format: yaml
  label: Timeular Folders API
  slug: timeular-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeular/openapi/timeular-folders-api-openapi.yml
- filename: timeular-leaves-api-openapi.yml
  format: yaml
  label: Timeular Leaves API
  slug: timeular-leaves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeular/openapi/timeular-leaves-api-openapi.yml
- filename: timeular-members-api-openapi.yml
  format: yaml
  label: Timeular Members API
  slug: timeular-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeular/openapi/timeular-members-api-openapi.yml
- filename: timeular-reports-api-openapi.yml
  format: yaml
  label: Timeular Reports API
  slug: timeular-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeular/openapi/timeular-reports-api-openapi.yml
- filename: timeular-tags-mentions-api-openapi.yml
  format: yaml
  label: Timeular Tags & Mentions API
  slug: timeular-tags-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeular/openapi/timeular-tags-mentions-api-openapi.yml
- filename: timeular-time-entries-api-openapi.yml
  format: yaml
  label: Timeular Time Entries API
  slug: timeular-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeular/openapi/timeular-time-entries-api-openapi.yml
- filename: timeular-users-api-openapi.yml
  format: yaml
  label: Timeular Users API
  slug: timeular-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeular/openapi/timeular-users-api-openapi.yml
- filename: timeular-webhooks-api-openapi.yml
  format: yaml
  label: Timeular Webhooks API
  slug: timeular-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeular/openapi/timeular-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: early.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jan 30 16:07:42 2027 GMT
  host: early.app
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
- cert_expires: Jan 31 13:04:49 2027 GMT
  host: developers.early.app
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
- cert_expires: Jul  1 01:02:35 2027 GMT
  host: api.early.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Timeular Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Timeular, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Timeular
provider_slug: timeular
slug: timeular-domain-security
source_filename: timeular-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: early.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:07:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.early.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:04:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.early.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 01:02:35 2027 GMT\n  hsts: null\ndomains:\n- domain: early.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/timeular/security/timeular-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Time Tracking
- Productivity
- Time Management
- Reporting
- Team Management
- Webhook
- Software-as-a-Service
---
