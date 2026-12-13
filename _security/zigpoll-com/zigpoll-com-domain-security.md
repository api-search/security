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
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zigpoll.com
  spf: true
hosts:
- cert_expires: Jan 31 09:27:27 2027 GMT
  host: zigpoll.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zigpoll Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zigpoll, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zigpoll
provider_slug: zigpoll-com
slug: zigpoll-com-domain-security
source_filename: zigpoll-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zigpoll.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 09:27:27 2027 GMT\n  hsts: false\ndomains:\n- domain: zigpoll.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zigpoll-com/security/zigpoll-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Surveys
- E-Commerce
- Shopify
- Customer Feedback
- Analytics
---
