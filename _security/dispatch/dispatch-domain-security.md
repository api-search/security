---
api_specs:
- filename: dispatch-appointments-api-openapi.yml
  format: yaml
  label: Dispatch Appointments API
  slug: dispatch-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-appointments-api-openapi.yml
- filename: dispatch-authentication-api-openapi.yml
  format: yaml
  label: Dispatch Authentication API
  slug: dispatch-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-authentication-api-openapi.yml
- filename: dispatch-brands-api-openapi.yml
  format: yaml
  label: Dispatch Brands API
  slug: dispatch-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-brands-api-openapi.yml
- filename: dispatch-customers-api-openapi.yml
  format: yaml
  label: Dispatch Customers API
  slug: dispatch-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-customers-api-openapi.yml
- filename: dispatch-files-api-openapi.yml
  format: yaml
  label: Dispatch Files API
  slug: dispatch-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-files-api-openapi.yml
- filename: dispatch-jobs-api-openapi.yml
  format: yaml
  label: Dispatch Jobs API
  slug: dispatch-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-jobs-api-openapi.yml
- filename: dispatch-organizations-api-openapi.yml
  format: yaml
  label: Dispatch Organizations API
  slug: dispatch-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-organizations-api-openapi.yml
- filename: dispatch-sources-api-openapi.yml
  format: yaml
  label: Dispatch Sources API
  slug: dispatch-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-sources-api-openapi.yml
- filename: dispatch-survey-responses-api-openapi.yml
  format: yaml
  label: Dispatch Survey Responses API
  slug: dispatch-survey-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-survey-responses-api-openapi.yml
- filename: dispatch-users-api-openapi.yml
  format: yaml
  label: Dispatch Users API
  slug: dispatch-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-users-api-openapi.yml
- filename: dispatch-work-orders-api-openapi.yml
  format: yaml
  label: Dispatch Work Orders API
  slug: dispatch-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-work-orders-api-openapi.yml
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
  domain: dispatch.me
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jan 28 22:49:04 2027 GMT
  host: dispatch.me
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  9 23:59:59 2027 GMT
  host: api.dispatch.me
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May  9 23:59:59 2027 GMT
  host: files-api.dispatch.me
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dispatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dispatch, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dispatch
provider_slug: dispatch
slug: dispatch-domain-security
source_filename: dispatch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dispatch.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:49:04 2027 GMT\n  hsts: false\n- host: api.dispatch.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: files-api.dispatch.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: dispatch.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/dispatch/security/dispatch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Field Service Management
- Service Orchestration
- Work Orders
- Scheduling
- Contractor Networks
- Home Services
- Warranty
- Customer Experience
- Logistics
- Company
---
