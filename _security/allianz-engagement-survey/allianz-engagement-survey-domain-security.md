---
api_specs:
- filename: allianz-engagement-survey-action-plans-api-openapi.yml
  format: yaml
  label: Allianz Engagement Survey Action Plans API
  slug: allianz-engagement-survey-action-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-engagement-survey/openapi/allianz-engagement-survey-action-plans-api-openapi.yml
- filename: allianz-engagement-survey-analytics-api-openapi.yml
  format: yaml
  label: Allianz Engagement Survey Analytics API
  slug: allianz-engagement-survey-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-engagement-survey/openapi/allianz-engagement-survey-analytics-api-openapi.yml
- filename: allianz-engagement-survey-participants-api-openapi.yml
  format: yaml
  label: Allianz Engagement Survey Participants API
  slug: allianz-engagement-survey-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-engagement-survey/openapi/allianz-engagement-survey-participants-api-openapi.yml
- filename: allianz-engagement-survey-responses-api-openapi.yml
  format: yaml
  label: Allianz Engagement Survey Responses API
  slug: allianz-engagement-survey-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-engagement-survey/openapi/allianz-engagement-survey-responses-api-openapi.yml
- filename: allianz-engagement-survey-surveys-api-openapi.yml
  format: yaml
  label: Allianz Engagement Survey Surveys API
  slug: allianz-engagement-survey-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-engagement-survey/openapi/allianz-engagement-survey-surveys-api-openapi.yml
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
  domain: allianz.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - google
  - webex
hosts:
- cert_expires: Feb  6 09:37:49 2027 GMT
  host: www.allianz.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 12:47:48 2027 GMT
  host: api.allianz.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Allianz Engagement Survey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Allianz Engagement Survey, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Allianz Engagement Survey
provider_slug: allianz-engagement-survey
slug: allianz-engagement-survey-domain-security
source_filename: allianz-engagement-survey-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.allianz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 09:37:49 2027 GMT\n  hsts: null\n- host: api.allianz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 12:47:48 2027 GMT\n  hsts: null\ndomains:\n- domain: allianz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - google\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/allianz-engagement-survey/security/allianz-engagement-survey-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Analytics
- Enterprise
- Human Resources
- Insurance
- Surveys
- Employee Experience
---
