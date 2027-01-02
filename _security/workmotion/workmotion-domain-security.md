---
api_specs:
- filename: workmotion-absences-api-openapi.yml
  format: yaml
  label: WorkMotion Absences API
  slug: workmotion-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmotion/openapi/workmotion-absences-api-openapi.yml
- filename: workmotion-contracts-api-openapi.yml
  format: yaml
  label: WorkMotion Contracts API
  slug: workmotion-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmotion/openapi/workmotion-contracts-api-openapi.yml
- filename: workmotion-cost-calculator-api-openapi.yml
  format: yaml
  label: WorkMotion Cost Calculator API
  slug: workmotion-cost-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmotion/openapi/workmotion-cost-calculator-api-openapi.yml
- filename: workmotion-documents-api-openapi.yml
  format: yaml
  label: WorkMotion Documents API
  slug: workmotion-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmotion/openapi/workmotion-documents-api-openapi.yml
- filename: workmotion-employees-api-openapi.yml
  format: yaml
  label: WorkMotion Employees API
  slug: workmotion-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmotion/openapi/workmotion-employees-api-openapi.yml
- filename: workmotion-onboarding-api-openapi.yml
  format: yaml
  label: WorkMotion Onboarding API
  slug: workmotion-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmotion/openapi/workmotion-onboarding-api-openapi.yml
- filename: workmotion-webhooks-api-openapi.yml
  format: yaml
  label: WorkMotion Webhooks API
  slug: workmotion-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmotion/openapi/workmotion-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workmotion.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 09:31:18 2027 GMT
  host: www.workmotion.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 14:03:19 2027 GMT
  host: workmotion.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: api.workmotion.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WorkMotion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WorkMotion, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WorkMotion
provider_slug: workmotion
slug: workmotion-domain-security
source_filename: workmotion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.workmotion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 09:31:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: workmotion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:03:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.workmotion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: workmotion.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/workmotion/security/workmotion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Employer of Record
- Global Employment
- Human Resources
- Payroll
- Onboarding
- Contractors
- Compliance
---
