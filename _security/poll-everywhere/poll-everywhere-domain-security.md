---
api_specs:
- filename: poll-everywhere-folders-api-openapi.yml
  format: yaml
  label: Poll Everywhere Folders API
  slug: poll-everywhere-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-folders-api-openapi.yml
- filename: poll-everywhere-key-api-openapi.yml
  format: yaml
  label: Poll Everywhere Key API
  slug: poll-everywhere-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-key-api-openapi.yml
- filename: poll-everywhere-participants-api-openapi.yml
  format: yaml
  label: Poll Everywhere Participants API
  slug: poll-everywhere-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-participants-api-openapi.yml
- filename: poll-everywhere-poll-responses-api-openapi.yml
  format: yaml
  label: Poll Everywhere Poll responses API
  slug: poll-everywhere-poll-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-poll-responses-api-openapi.yml
- filename: poll-everywhere-polls-api-openapi.yml
  format: yaml
  label: Poll Everywhere Polls API
  slug: poll-everywhere-polls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-polls-api-openapi.yml
- filename: poll-everywhere-presenters-api-openapi.yml
  format: yaml
  label: Poll Everywhere Presenters API
  slug: poll-everywhere-presenters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-presenters-api-openapi.yml
- filename: poll-everywhere-slides-api-openapi.yml
  format: yaml
  label: Poll Everywhere Slides API
  slug: poll-everywhere-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-slides-api-openapi.yml
- filename: poll-everywhere-survey-responses-api-openapi.yml
  format: yaml
  label: Poll Everywhere Survey responses API
  slug: poll-everywhere-survey-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-survey-responses-api-openapi.yml
- filename: poll-everywhere-surveys-api-openapi.yml
  format: yaml
  label: Poll Everywhere Surveys API
  slug: poll-everywhere-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-surveys-api-openapi.yml
- filename: poll-everywhere-themes-api-openapi.yml
  format: yaml
  label: Poll Everywhere Themes API
  slug: poll-everywhere-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-themes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: polleverywhere.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - amazon-ses
  - apple
  - cisco
  - globalsign
  - google
  - microsoft
  - notion
  - stripe
  - zoom
hosts:
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: www.polleverywhere.com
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
name: Poll Everywhere Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Poll Everywhere, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Poll Everywhere
provider_slug: poll-everywhere
slug: poll-everywhere-domain-security
source_filename: poll-everywhere-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.polleverywhere.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: polleverywhere.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - amazon-ses\n  - apple\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  - notion\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/poll-everywhere/security/poll-everywhere-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Audience Response
- Live Polling
- Surveys
- Education Technology
- Presentations
- Event
- MCP
---
