---
api_specs:
- filename: delighted-autopilot-api-openapi.yml
  format: yaml
  label: Delighted Autopilot API
  slug: delighted-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delighted/openapi/delighted-autopilot-api-openapi.yml
- filename: delighted-bounces-api-openapi.yml
  format: yaml
  label: Delighted Bounces API
  slug: delighted-bounces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delighted/openapi/delighted-bounces-api-openapi.yml
- filename: delighted-metrics-api-openapi.yml
  format: yaml
  label: Delighted Metrics API
  slug: delighted-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delighted/openapi/delighted-metrics-api-openapi.yml
- filename: delighted-people-api-openapi.yml
  format: yaml
  label: Delighted People API
  slug: delighted-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delighted/openapi/delighted-people-api-openapi.yml
- filename: delighted-survey-responses-api-openapi.yml
  format: yaml
  label: Delighted Survey Responses API
  slug: delighted-survey-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delighted/openapi/delighted-survey-responses-api-openapi.yml
- filename: delighted-unsubscribes-api-openapi.yml
  format: yaml
  label: Delighted Unsubscribes API
  slug: delighted-unsubscribes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delighted/openapi/delighted-unsubscribes-api-openapi.yml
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
  domain: delighted.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Jun 18 15:30:11 2027 GMT
  host: delighted.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: app.delighted.com
  https: false
  https_record:
    present: false
- host: api.delighted.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Delighted Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Delighted, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Delighted
provider_slug: delighted
slug: delighted-domain-security
source_filename: delighted-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: delighted.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 15:30:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.delighted.com\n  https_record:\n    present: false\n  https: false\n- host: api.delighted.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: delighted.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/delighted/security/delighted-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- NPS
- CSAT
- CES
- Customer Effort Score
- Surveys
- Customer Experience
- Feedback
- eNPS
---
