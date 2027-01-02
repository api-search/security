---
api_specs:
- filename: avoma-calls-api-openapi.yml
  format: yaml
  label: Avoma Calls API
  slug: avoma-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-calls-api-openapi.yml
- filename: avoma-custom-category-api-openapi.yml
  format: yaml
  label: Avoma Custom Category API
  slug: avoma-custom-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-custom-category-api-openapi.yml
- filename: avoma-engagement-analytics-api-openapi.yml
  format: yaml
  label: Avoma Engagement Analytics API
  slug: avoma-engagement-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-engagement-analytics-api-openapi.yml
- filename: avoma-meeting-outcomes-api-openapi.yml
  format: yaml
  label: Avoma Meeting Outcomes API
  slug: avoma-meeting-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-meeting-outcomes-api-openapi.yml
- filename: avoma-meeting-types-api-openapi.yml
  format: yaml
  label: Avoma Meeting Types API
  slug: avoma-meeting-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-meeting-types-api-openapi.yml
- filename: avoma-meetings-api-openapi.yml
  format: yaml
  label: Avoma Meetings API
  slug: avoma-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-meetings-api-openapi.yml
- filename: avoma-meetings-sentiments-api-openapi.yml
  format: yaml
  label: Avoma Meetings Sentiments API
  slug: avoma-meetings-sentiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-meetings-sentiments-api-openapi.yml
- filename: avoma-notes-api-openapi.yml
  format: yaml
  label: Avoma Notes API
  slug: avoma-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-notes-api-openapi.yml
- filename: avoma-recording-api-openapi.yml
  format: yaml
  label: Avoma Recording API
  slug: avoma-recording-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-recording-api-openapi.yml
- filename: avoma-revenue-intelligence-beta-api-openapi.yml
  format: yaml
  label: Avoma Revenue Intelligence [Beta] API
  slug: avoma-revenue-intelligence-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-revenue-intelligence-beta-api-openapi.yml
- filename: avoma-scorecard-evaluations-api-openapi.yml
  format: yaml
  label: Avoma Scorecard Evaluations API
  slug: avoma-scorecard-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-scorecard-evaluations-api-openapi.yml
- filename: avoma-scorecards-api-openapi.yml
  format: yaml
  label: Avoma Scorecards API
  slug: avoma-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-scorecards-api-openapi.yml
- filename: avoma-smart-category-api-openapi.yml
  format: yaml
  label: Avoma Smart Category API
  slug: avoma-smart-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-smart-category-api-openapi.yml
- filename: avoma-snippets-api-openapi.yml
  format: yaml
  label: Avoma Snippets API
  slug: avoma-snippets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-snippets-api-openapi.yml
- filename: avoma-templates-api-openapi.yml
  format: yaml
  label: Avoma Templates API
  slug: avoma-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-templates-api-openapi.yml
- filename: avoma-transcriptions-api-openapi.yml
  format: yaml
  label: Avoma Transcriptions API
  slug: avoma-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-transcriptions-api-openapi.yml
- filename: avoma-users-api-openapi.yml
  format: yaml
  label: Avoma Users API
  slug: avoma-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-users-api-openapi.yml
- filename: avoma-webhooks-api-openapi.yml
  format: yaml
  label: Avoma Webhooks API
  slug: avoma-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoma/openapi/avoma-webhooks-api-openapi.yml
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
  domain: avoma.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - zoom
hosts:
- cert_expires: Feb  9 12:03:10 2027 GMT
  host: www.avoma.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  2 01:10:48 2027 GMT
  host: dev.avoma.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: api.avoma.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Avoma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Avoma, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Avoma
provider_slug: avoma
slug: avoma-domain-security
source_filename: avoma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.avoma.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:03:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.avoma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 01:10:48 2027 GMT\n  hsts: false\n- host: api.avoma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: avoma.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avoma/security/avoma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Meeting Assistant
- Sales Enablement
- Automation
- Productivity
---
