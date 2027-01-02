---
api_specs:
- filename: qarera-com-admin-api-openapi.yml
  format: yaml
  label: Qarera Admin API
  slug: qarera-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-admin-api-openapi.yml
- filename: qarera-com-alerts-api-openapi.yml
  format: yaml
  label: Qarera Alerts API
  slug: qarera-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-alerts-api-openapi.yml
- filename: qarera-com-autoapply-api-openapi.yml
  format: yaml
  label: Qarera Autoapply API
  slug: qarera-com-autoapply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-autoapply-api-openapi.yml
- filename: qarera-com-checklists-api-openapi.yml
  format: yaml
  label: Qarera Checklists API
  slug: qarera-com-checklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-checklists-api-openapi.yml
- filename: qarera-com-email-api-openapi.yml
  format: yaml
  label: Qarera Email API
  slug: qarera-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-email-api-openapi.yml
- filename: qarera-com-extract-api-openapi.yml
  format: yaml
  label: Qarera Extract API
  slug: qarera-com-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-extract-api-openapi.yml
- filename: qarera-com-health-api-openapi.yml
  format: yaml
  label: Qarera Health API
  slug: qarera-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-health-api-openapi.yml
- filename: qarera-com-job-copilot-api-api-openapi.yml
  format: yaml
  label: Qarera Job Copilot API
  slug: qarera-com-job-copilot-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-job-copilot-api-api-openapi.yml
- filename: qarera-com-jobs-api-openapi.yml
  format: yaml
  label: Qarera Jobs API
  slug: qarera-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-jobs-api-openapi.yml
- filename: qarera-com-landing-api-openapi.yml
  format: yaml
  label: Qarera Landing API
  slug: qarera-com-landing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-landing-api-openapi.yml
- filename: qarera-com-partner-api-openapi.yml
  format: yaml
  label: Qarera Partner API
  slug: qarera-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-partner-api-openapi.yml
- filename: qarera-com-pass-api-openapi.yml
  format: yaml
  label: Qarera Pass API
  slug: qarera-com-pass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-pass-api-openapi.yml
- filename: qarera-com-profile-api-openapi.yml
  format: yaml
  label: Qarera Profile API
  slug: qarera-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-profile-api-openapi.yml
- filename: qarera-com-resumes-api-openapi.yml
  format: yaml
  label: Qarera Resumes API
  slug: qarera-com-resumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-resumes-api-openapi.yml
- filename: qarera-com-share-api-openapi.yml
  format: yaml
  label: Qarera Share API
  slug: qarera-com-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-share-api-openapi.yml
- filename: qarera-com-templates-api-openapi.yml
  format: yaml
  label: Qarera Templates API
  slug: qarera-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-templates-api-openapi.yml
- filename: qarera-com-tools-api-openapi.yml
  format: yaml
  label: Qarera Tools API
  slug: qarera-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-tools-api-openapi.yml
- filename: qarera-com-user-jobs-api-openapi.yml
  format: yaml
  label: Qarera User Jobs API
  slug: qarera-com-user-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qarera-com/openapi/qarera-com-user-jobs-api-openapi.yml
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
  domain: qarera.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 11:04:39 2027 GMT
  host: qarera.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 15:10:59 2027 GMT
  host: api.qarera.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Qarera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qarera, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Qarera
provider_slug: qarera-com
slug: qarera-com-domain-security
source_filename: qarera-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qarera.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 11:04:39 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.qarera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:10:59 2027 GMT\n  hsts: null\ndomains:\n- domain: qarera.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qarera-com/security/qarera-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Job Search
- Artificial Intelligence
- Resume Builder
- International
---
