---
api_specs:
- filename: wufoo-webhooks-asyncapi.yml
  format: yaml
  label: Wufoo Webhooks
  slug: wufoo-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/wufoo/asyncapi/wufoo-webhooks-asyncapi.yml
- filename: wufoo-comments-api-openapi.yml
  format: yaml
  label: Wufoo Comments API
  slug: wufoo-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wufoo/openapi/wufoo-comments-api-openapi.yml
- filename: wufoo-entries-api-openapi.yml
  format: yaml
  label: Wufoo Entries API
  slug: wufoo-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wufoo/openapi/wufoo-entries-api-openapi.yml
- filename: wufoo-fields-api-openapi.yml
  format: yaml
  label: Wufoo Fields API
  slug: wufoo-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wufoo/openapi/wufoo-fields-api-openapi.yml
- filename: wufoo-forms-api-openapi.yml
  format: yaml
  label: Wufoo Forms API
  slug: wufoo-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wufoo/openapi/wufoo-forms-api-openapi.yml
- filename: wufoo-login-api-openapi.yml
  format: yaml
  label: Wufoo Login API
  slug: wufoo-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wufoo/openapi/wufoo-login-api-openapi.yml
- filename: wufoo-reports-api-openapi.yml
  format: yaml
  label: Wufoo Reports API
  slug: wufoo-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wufoo/openapi/wufoo-reports-api-openapi.yml
- filename: wufoo-users-api-openapi.yml
  format: yaml
  label: Wufoo Users API
  slug: wufoo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wufoo/openapi/wufoo-users-api-openapi.yml
- filename: wufoo-webhooks-api-openapi.yml
  format: yaml
  label: Wufoo Webhooks API
  slug: wufoo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wufoo/openapi/wufoo-webhooks-api-openapi.yml
- filename: wufoo-widgets-api-openapi.yml
  format: yaml
  label: Wufoo Widgets API
  slug: wufoo-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wufoo/openapi/wufoo-widgets-api-openapi.yml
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
  domain: wufoo.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - globalsign
  - google
  - microsoft
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: surveymonkey.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: www.wufoo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: help.surveymonkey.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Wufoo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wufoo, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wufoo
provider_slug: wufoo
slug: wufoo-domain-security
source_filename: wufoo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wufoo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.surveymonkey.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wufoo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: surveymonkey.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wufoo/security/wufoo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Forms
- Form Builder
- Surveys
- Data Collection
- Webhook
- Payments
- SurveyMonkey
---
