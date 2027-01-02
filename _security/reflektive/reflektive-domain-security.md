---
api_specs:
- filename: reflektive-real-time-feedback-v1-api-openapi.yml
  format: yaml
  label: Reflektive Real-time Feedback (v1) API
  slug: reflektive-real-time-feedback-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflektive/openapi/reflektive-real-time-feedback-v1-api-openapi.yml
- filename: reflektive-real-time-feedback-v2-api-openapi.yml
  format: yaml
  label: Reflektive Real-time Feedback (v2) API
  slug: reflektive-real-time-feedback-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflektive/openapi/reflektive-real-time-feedback-v2-api-openapi.yml
- filename: reflektive-reports-api-openapi.yml
  format: yaml
  label: Reflektive Reports API
  slug: reflektive-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflektive/openapi/reflektive-reports-api-openapi.yml
- filename: reflektive-tasks-api-openapi.yml
  format: yaml
  label: Reflektive Tasks API
  slug: reflektive-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reflektive/openapi/reflektive-tasks-api-openapi.yml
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
  domain: reflektive.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: www.reflektive.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 17 01:05:18 2027 GMT
  host: docs.api.reflektive.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: api.reflektive.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reflektive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reflektive, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Reflektive
provider_slug: reflektive
slug: reflektive-domain-security
source_filename: reflektive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.reflektive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.api.reflektive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 01:05:18 2027 GMT\n  hsts: false\n- host: api.reflektive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: reflektive.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/reflektive/security/reflektive-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Performance Management
- Human Resources
- Employee Feedback
- Goal Tracking
- Engagement Surveys
- Reviews
- People Analytics
- REST API
---
