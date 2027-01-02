---
api_specs:
- filename: aitraining-jobs-pay-csv-api-openapi.yml
  format: yaml
  label: AITraining.jobs Pay.csv API
  slug: aitraining-jobs-pay-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitraining-jobs/openapi/aitraining-jobs-pay-csv-api-openapi.yml
- filename: aitraining-jobs-pay-json-api-openapi.yml
  format: yaml
  label: AITraining.jobs Pay.json API
  slug: aitraining-jobs-pay-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitraining-jobs/openapi/aitraining-jobs-pay-json-api-openapi.yml
- filename: aitraining-jobs-roles-json-api-openapi.yml
  format: yaml
  label: AITraining.jobs Roles.json API
  slug: aitraining-jobs-roles-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitraining-jobs/openapi/aitraining-jobs-roles-json-api-openapi.yml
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
  domain: aitraining.jobs
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 22:16:42 2027 GMT
  host: aitraining.jobs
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
name: AITraining.jobs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AITraining.jobs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: AITraining.jobs
provider_slug: aitraining-jobs
slug: aitraining-jobs-domain-security
source_filename: aitraining-jobs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aitraining.jobs\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:16:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aitraining.jobs\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aitraining-jobs/security/aitraining-jobs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Job
- Data
- Training
---
