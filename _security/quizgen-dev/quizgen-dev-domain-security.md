---
api_specs:
- filename: quizgen-dev-account-api-openapi.yml
  format: yaml
  label: QuizGen Account API
  slug: quizgen-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-account-api-openapi.yml
- filename: quizgen-dev-delivery-api-openapi.yml
  format: yaml
  label: QuizGen Delivery API
  slug: quizgen-dev-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-delivery-api-openapi.yml
- filename: quizgen-dev-quizzes-api-openapi.yml
  format: yaml
  label: QuizGen Quizzes API
  slug: quizgen-dev-quizzes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-quizzes-api-openapi.yml
- filename: quizgen-dev-responses-api-openapi.yml
  format: yaml
  label: QuizGen Responses API
  slug: quizgen-dev-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-responses-api-openapi.yml
- filename: quizgen-dev-webhooks-api-openapi.yml
  format: yaml
  label: QuizGen Webhooks API
  slug: quizgen-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-webhooks-api-openapi.yml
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
  domain: quizgen.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 07:03:30 2027 GMT
  host: quizgen.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QuizGen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuizGen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: QuizGen
provider_slug: quizgen-dev
slug: quizgen-dev-domain-security
source_filename: quizgen-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quizgen.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 07:03:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quizgen.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quizgen-dev/security/quizgen-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI quiz generator
- Form Builder
- Lead Qualification
- event signups
- Payment Forms
- Customer Feedback
---
