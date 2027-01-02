---
api_specs:
- filename: camtasia-assets-api-openapi.yml
  format: yaml
  label: Camtasia Assets API
  slug: camtasia-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camtasia/openapi/camtasia-assets-api-openapi.yml
- filename: camtasia-categories-api-openapi.yml
  format: yaml
  label: Camtasia Categories API
  slug: camtasia-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camtasia/openapi/camtasia-categories-api-openapi.yml
- filename: camtasia-downloads-api-openapi.yml
  format: yaml
  label: Camtasia Downloads API
  slug: camtasia-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camtasia/openapi/camtasia-downloads-api-openapi.yml
- filename: camtasia-libraries-api-openapi.yml
  format: yaml
  label: Camtasia Libraries API
  slug: camtasia-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camtasia/openapi/camtasia-libraries-api-openapi.yml
- filename: camtasia-media-api-openapi.yml
  format: yaml
  label: Camtasia Media API
  slug: camtasia-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camtasia/openapi/camtasia-media-api-openapi.yml
- filename: camtasia-productions-api-openapi.yml
  format: yaml
  label: Camtasia Productions API
  slug: camtasia-productions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camtasia/openapi/camtasia-productions-api-openapi.yml
- filename: camtasia-projects-api-openapi.yml
  format: yaml
  label: Camtasia Projects API
  slug: camtasia-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camtasia/openapi/camtasia-projects-api-openapi.yml
- filename: camtasia-recordings-api-openapi.yml
  format: yaml
  label: Camtasia Recordings API
  slug: camtasia-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camtasia/openapi/camtasia-recordings-api-openapi.yml
- filename: camtasia-templates-api-openapi.yml
  format: yaml
  label: Camtasia Templates API
  slug: camtasia-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camtasia/openapi/camtasia-templates-api-openapi.yml
- filename: camtasia-tracks-api-openapi.yml
  format: yaml
  label: Camtasia Tracks API
  slug: camtasia-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camtasia/openapi/camtasia-tracks-api-openapi.yml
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
  domain: techsmith.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - docusign
  - facebook
  - globalsign
  - google
  - openai
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: screencast.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Jan 22 14:02:05 2027 GMT
  host: www.techsmith.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 14:02:05 2027 GMT
  host: app.screencast.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 16:12:46 2027 GMT
  host: api.techsmith.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Camtasia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Camtasia, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Camtasia
provider_slug: camtasia
slug: camtasia-domain-security
source_filename: camtasia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.techsmith.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 14:02:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.screencast.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 14:02:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.techsmith.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 16:12:46 2027 GMT\n  hsts: null\ndomains:\n- domain: techsmith.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: screencast.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/camtasia/security/camtasia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Screen Recording
- Video Editing
- Tutorial Creation
- E-Learning
- Screencast
- oEmbed
- SDK
---
