---
api_specs:
- filename: wootric-declines-api-openapi.yml
  format: yaml
  label: Wootric Declines API
  slug: wootric-declines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wootric/openapi/wootric-declines-api-openapi.yml
- filename: wootric-email-surveys-api-openapi.yml
  format: yaml
  label: Wootric Email Surveys API
  slug: wootric-email-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wootric/openapi/wootric-email-surveys-api-openapi.yml
- filename: wootric-end-users-api-openapi.yml
  format: yaml
  label: Wootric End Users API
  slug: wootric-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wootric/openapi/wootric-end-users-api-openapi.yml
- filename: wootric-metrics-api-openapi.yml
  format: yaml
  label: Wootric Metrics API
  slug: wootric-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wootric/openapi/wootric-metrics-api-openapi.yml
- filename: wootric-responses-api-openapi.yml
  format: yaml
  label: Wootric Responses API
  slug: wootric-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wootric/openapi/wootric-responses-api-openapi.yml
- filename: wootric-segments-api-openapi.yml
  format: yaml
  label: Wootric Segments API
  slug: wootric-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wootric/openapi/wootric-segments-api-openapi.yml
- filename: wootric-settings-api-openapi.yml
  format: yaml
  label: Wootric Settings API
  slug: wootric-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wootric/openapi/wootric-settings-api-openapi.yml
- filename: wootric-survey-templates-api-openapi.yml
  format: yaml
  label: Wootric Survey Templates API
  slug: wootric-survey-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wootric/openapi/wootric-survey-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - wp.wpenginepowered.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: wootric.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - microsoft
hosts:
- cert_expires: Mar  1 05:53:13 2027 GMT
  host: wootric.com
  hsts: false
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
- cert_expires: Jan 21 19:46:18 2027 GMT
  host: docs.wootric.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 06:19:08 2027 GMT
  host: api.wootric.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wootric Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wootric, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Wootric
provider_slug: wootric
slug: wootric-domain-security
source_filename: wootric-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wootric.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 05:53:13 2027 GMT\n  hsts: false\n- host: docs.wootric.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 19:46:18 2027 GMT\n  hsts: false\n- host: api.wootric.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:19:08 2027 GMT\n  hsts: null\ndomains:\n- domain: wootric.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - wp.wpenginepowered.com.\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/wootric/security/wootric-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Customer Experience
- NPS
- CSAT
- CES
- Customer Effort Score
- Surveys
- Feedback
- Voice of the Customer
---
