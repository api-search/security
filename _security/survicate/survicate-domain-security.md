---
api_specs:
- filename: survicate-personal-data-api-openapi.yml
  format: yaml
  label: Survicate Personal Data API
  slug: survicate-personal-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/survicate/openapi/survicate-personal-data-api-openapi.yml
- filename: survicate-respondents-api-openapi.yml
  format: yaml
  label: Survicate Respondents API
  slug: survicate-respondents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/survicate/openapi/survicate-respondents-api-openapi.yml
- filename: survicate-responses-api-openapi.yml
  format: yaml
  label: Survicate Responses API
  slug: survicate-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/survicate/openapi/survicate-responses-api-openapi.yml
- filename: survicate-surveys-api-openapi.yml
  format: yaml
  label: Survicate Surveys API
  slug: survicate-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/survicate/openapi/survicate-surveys-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: survicate.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - hubspot
  - microsoft
  - miro
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: survicate.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 18:49:16 2027 GMT
  host: developers.survicate.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: data.survicate.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Survicate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Survicate, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Survicate
provider_slug: survicate
slug: survicate-domain-security
source_filename: survicate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: survicate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.survicate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 18:49:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: data.survicate.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: survicate.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - hubspot\n  - microsoft\n  - miro\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/survicate/security/survicate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Surveys
- Customer Feedback
- NPS
- User Research
- Feedback Analytics
- CRM Integration
- Customer Experience
---
