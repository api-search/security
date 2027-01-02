---
api_specs:
- filename: vitally-accounts-api-openapi.yml
  format: yaml
  label: Vitally Accounts API
  slug: vitally-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-accounts-api-openapi.yml
- filename: vitally-admins-api-openapi.yml
  format: yaml
  label: Vitally Admins API
  slug: vitally-admins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-admins-api-openapi.yml
- filename: vitally-conversations-api-openapi.yml
  format: yaml
  label: Vitally Conversations API
  slug: vitally-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-conversations-api-openapi.yml
- filename: vitally-custom-objects-api-openapi.yml
  format: yaml
  label: Vitally Custom Objects API
  slug: vitally-custom-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-custom-objects-api-openapi.yml
- filename: vitally-notes-api-openapi.yml
  format: yaml
  label: Vitally Notes API
  slug: vitally-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-notes-api-openapi.yml
- filename: vitally-nps-responses-api-openapi.yml
  format: yaml
  label: Vitally NPS Responses API
  slug: vitally-nps-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-nps-responses-api-openapi.yml
- filename: vitally-organizations-api-openapi.yml
  format: yaml
  label: Vitally Organizations API
  slug: vitally-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-organizations-api-openapi.yml
- filename: vitally-tasks-api-openapi.yml
  format: yaml
  label: Vitally Tasks API
  slug: vitally-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-tasks-api-openapi.yml
- filename: vitally-users-api-openapi.yml
  format: yaml
  label: Vitally Users API
  slug: vitally-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-users-api-openapi.yml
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
  domain: vitally.io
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
  - hubspot
  - microsoft
  - zoom
hosts:
- cert_expires: Jan 18 08:17:54 2027 GMT
  host: vitally.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: docs.vitally.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: rest.vitally.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vitally Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vitally, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vitally
provider_slug: vitally
slug: vitally-domain-security
source_filename: vitally-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vitally.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 08:17:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.vitally.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: false\n- host: rest.vitally.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: vitally.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/vitally/security/vitally-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Customer Success
- Software-as-a-Service
- CRM
- NPS
- Surveys
- Analytics
- Artificial Intelligence
---
