---
api_specs:
- filename: customer-alliance-analytics-api-openapi.yml
  format: yaml
  label: Customer Alliance Analytics API
  slug: customer-alliance-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customer-alliance/openapi/customer-alliance-analytics-api-openapi.yml
- filename: customer-alliance-guests-api-openapi.yml
  format: yaml
  label: Customer Alliance Guests API
  slug: customer-alliance-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customer-alliance/openapi/customer-alliance-guests-api-openapi.yml
- filename: customer-alliance-identity-api-openapi.yml
  format: yaml
  label: Customer Alliance Identity API
  slug: customer-alliance-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customer-alliance/openapi/customer-alliance-identity-api-openapi.yml
- filename: customer-alliance-insights-api-openapi.yml
  format: yaml
  label: Customer Alliance Insights API
  slug: customer-alliance-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customer-alliance/openapi/customer-alliance-insights-api-openapi.yml
- filename: customer-alliance-nodes-api-openapi.yml
  format: yaml
  label: Customer Alliance Nodes API
  slug: customer-alliance-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customer-alliance/openapi/customer-alliance-nodes-api-openapi.yml
- filename: customer-alliance-reviews-api-openapi.yml
  format: yaml
  label: Customer Alliance Reviews API
  slug: customer-alliance-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customer-alliance/openapi/customer-alliance-reviews-api-openapi.yml
- filename: customer-alliance-surveys-api-openapi.yml
  format: yaml
  label: Customer Alliance Surveys API
  slug: customer-alliance-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customer-alliance/openapi/customer-alliance-surveys-api-openapi.yml
- filename: customer-alliance-webhook-events-api-openapi.yml
  format: yaml
  label: Customer Alliance Webhook events API
  slug: customer-alliance-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customer-alliance/openapi/customer-alliance-webhook-events-api-openapi.yml
- filename: customer-alliance-webhooks-api-openapi.yml
  format: yaml
  label: Customer Alliance Webhooks API
  slug: customer-alliance-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customer-alliance/openapi/customer-alliance-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: customer-alliance.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 14:20:19 2027 GMT
  host: customer-alliance.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 20:55:38 2027 GMT
  host: docs.customer-alliance.com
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
- cert_expires: Mar  6 04:53:30 2027 GMT
  host: app.customer-alliance.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Customer Alliance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Customer Alliance, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Customer Alliance
provider_slug: customer-alliance
slug: customer-alliance-domain-security
source_filename: customer-alliance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: customer-alliance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:20:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.customer-alliance.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:55:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.customer-alliance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 04:53:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: customer-alliance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/customer-alliance/security/customer-alliance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hospitality
- Review Management
- Software-as-a-Service
- Hotels
---
