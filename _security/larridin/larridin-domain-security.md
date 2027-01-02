---
api_specs:
- filename: larridin-adoption-api-openapi.yml
  format: yaml
  label: Larridin Adoption API
  slug: larridin-adoption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/larridin/openapi/larridin-adoption-api-openapi.yml
- filename: larridin-proficiency-api-openapi.yml
  format: yaml
  label: Larridin Proficiency API
  slug: larridin-proficiency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/larridin/openapi/larridin-proficiency-api-openapi.yml
- filename: larridin-surveys-api-openapi.yml
  format: yaml
  label: Larridin Surveys API
  slug: larridin-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/larridin/openapi/larridin-surveys-api-openapi.yml
- filename: larridin-tools-api-openapi.yml
  format: yaml
  label: Larridin Tools API
  slug: larridin-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/larridin/openapi/larridin-tools-api-openapi.yml
- filename: larridin-workflow-intelligence-api-openapi.yml
  format: yaml
  label: Larridin Workflow Intelligence API
  slug: larridin-workflow-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/larridin/openapi/larridin-workflow-intelligence-api-openapi.yml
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
  domain: larridin.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 08:31:09 2027 GMT
  host: larridin.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 21:42:36 2027 GMT
  host: docs.larridin.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 16:52:55 2027 GMT
  host: scout-api.larridin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Larridin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Larridin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Larridin
provider_slug: larridin
slug: larridin-domain-security
source_filename: larridin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: larridin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 08:31:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.larridin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 21:42:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: scout-api.larridin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 16:52:55 2027 GMT\n  hsts: null\ndomains:\n- domain: larridin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/larridin/security/larridin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Adoption
- AI Governance
- Analytics
- Developer Productivity
- Developer Intelligence
- Workflow Intelligence
- Enterprise Software
- Observability
---
