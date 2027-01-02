---
api_specs:
- filename: zigpoll-com-account-api-openapi.yml
  format: yaml
  label: Zigpoll Account API
  slug: zigpoll-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-account-api-openapi.yml
- filename: zigpoll-com-accounts-api-openapi.yml
  format: yaml
  label: Zigpoll Accounts API
  slug: zigpoll-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-accounts-api-openapi.yml
- filename: zigpoll-com-commit-api-openapi.yml
  format: yaml
  label: Zigpoll Commit API
  slug: zigpoll-com-commit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-commit-api-openapi.yml
- filename: zigpoll-com-emails-api-openapi.yml
  format: yaml
  label: Zigpoll Emails API
  slug: zigpoll-com-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-emails-api-openapi.yml
- filename: zigpoll-com-generate-survey-link-api-openapi.yml
  format: yaml
  label: Zigpoll Generate Survey Link API
  slug: zigpoll-com-generate-survey-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-generate-survey-link-api-openapi.yml
- filename: zigpoll-com-insights-api-openapi.yml
  format: yaml
  label: Zigpoll Insights API
  slug: zigpoll-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-insights-api-openapi.yml
- filename: zigpoll-com-me-api-openapi.yml
  format: yaml
  label: Zigpoll Me API
  slug: zigpoll-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-me-api-openapi.yml
- filename: zigpoll-com-participants-api-openapi.yml
  format: yaml
  label: Zigpoll Participants API
  slug: zigpoll-com-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-participants-api-openapi.yml
- filename: zigpoll-com-poll-api-openapi.yml
  format: yaml
  label: Zigpoll Poll API
  slug: zigpoll-com-poll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-poll-api-openapi.yml
- filename: zigpoll-com-polls-api-openapi.yml
  format: yaml
  label: Zigpoll Polls API
  slug: zigpoll-com-polls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-polls-api-openapi.yml
- filename: zigpoll-com-research-api-openapi.yml
  format: yaml
  label: Zigpoll Research API
  slug: zigpoll-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-research-api-openapi.yml
- filename: zigpoll-com-responses-api-openapi.yml
  format: yaml
  label: Zigpoll Responses API
  slug: zigpoll-com-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-responses-api-openapi.yml
- filename: zigpoll-com-send-email-api-openapi.yml
  format: yaml
  label: Zigpoll Send Email API
  slug: zigpoll-com-send-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-send-email-api-openapi.yml
- filename: zigpoll-com-send-sms-api-openapi.yml
  format: yaml
  label: Zigpoll Send Sms API
  slug: zigpoll-com-send-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-send-sms-api-openapi.yml
- filename: zigpoll-com-slide-api-openapi.yml
  format: yaml
  label: Zigpoll Slide API
  slug: zigpoll-com-slide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-slide-api-openapi.yml
- filename: zigpoll-com-slides-api-openapi.yml
  format: yaml
  label: Zigpoll Slides API
  slug: zigpoll-com-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-slides-api-openapi.yml
- filename: zigpoll-com-webhooks-api-openapi.yml
  format: yaml
  label: Zigpoll Webhooks API
  slug: zigpoll-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-webhooks-api-openapi.yml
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
  domain: zigpoll.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 09:27:27 2027 GMT
  host: zigpoll.com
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
- cert_expires: Feb 17 22:51:29 2027 GMT
  host: apidocs.zigpoll.com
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
- cert_expires: Jan 31 09:27:27 2027 GMT
  host: v1.zigpoll.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zigpoll Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zigpoll, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zigpoll
provider_slug: zigpoll-com
slug: zigpoll-com-domain-security
source_filename: zigpoll-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zigpoll.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 09:27:27 2027 GMT\n  hsts: false\n- host: apidocs.zigpoll.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:51:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: v1.zigpoll.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 09:27:27 2027 GMT\n  hsts: false\ndomains:\n- domain: zigpoll.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zigpoll-com/security/zigpoll-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Surveys
- E-Commerce
- Shopify
- Customer Feedback
- Analytics
---
