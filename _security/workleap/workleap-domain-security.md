---
api_specs:
- filename: workleap-attributes-api-openapi.yml
  format: yaml
  label: Workleap Attributes API
  slug: workleap-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workleap/openapi/workleap-attributes-api-openapi.yml
- filename: workleap-engagement-api-openapi.yml
  format: yaml
  label: Workleap Engagement API
  slug: workleap-engagement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workleap/openapi/workleap-engagement-api-openapi.yml
- filename: workleap-feedback-api-openapi.yml
  format: yaml
  label: Workleap Feedback API
  slug: workleap-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workleap/openapi/workleap-feedback-api-openapi.yml
- filename: workleap-goodvibes-api-openapi.yml
  format: yaml
  label: Workleap GoodVibes API
  slug: workleap-goodvibes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workleap/openapi/workleap-goodvibes-api-openapi.yml
- filename: workleap-groups-api-openapi.yml
  format: yaml
  label: Workleap Groups API
  slug: workleap-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workleap/openapi/workleap-groups-api-openapi.yml
- filename: workleap-provisioning-api-openapi.yml
  format: yaml
  label: Workleap Provisioning API
  slug: workleap-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workleap/openapi/workleap-provisioning-api-openapi.yml
- filename: workleap-users-api-openapi.yml
  format: yaml
  label: Workleap Users API
  slug: workleap-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workleap/openapi/workleap-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: workleap.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - miro
  - openai
  - slack
  - zoom
hosts:
- cert_expires: Feb 28 18:06:48 2027 GMT
  host: workleap.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 19:46:27 2027 GMT
  host: docs.api.workleap.com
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
- cert_expires: Feb 11 13:27:30 2027 GMT
  host: api.workleap.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Workleap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workleap, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Workleap
provider_slug: workleap
slug: workleap-domain-security
source_filename: workleap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workleap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:06:48 2027 GMT\n  hsts: false\n- host: docs.api.workleap.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 19:46:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.workleap.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:27:30 2027 GMT\n  hsts: null\ndomains:\n- domain: workleap.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  -\
  \ openai\n  - slack\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workleap/security/workleap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Employee Experience
- Human Resources
- Engagement
- Pulse Surveys
- Performance Management
- Officevibe
- User Provisioning
- HRIS
- Recognition
- Onboarding
---
