---
api_specs:
- filename: quiz-video-account-api-openapi.yml
  format: yaml
  label: Quiz.video Account API
  slug: quiz-video-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-account-api-openapi.yml
- filename: quiz-video-flashcards-api-openapi.yml
  format: yaml
  label: Quiz.video Flashcards API
  slug: quiz-video-flashcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-flashcards-api-openapi.yml
- filename: quiz-video-hooks-api-openapi.yml
  format: yaml
  label: Quiz.video Hooks API
  slug: quiz-video-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-hooks-api-openapi.yml
- filename: quiz-video-media-api-openapi.yml
  format: yaml
  label: Quiz.video Media API
  slug: quiz-video-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-media-api-openapi.yml
- filename: quiz-video-questions-api-openapi.yml
  format: yaml
  label: Quiz.video Questions API
  slug: quiz-video-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-questions-api-openapi.yml
- filename: quiz-video-quizzes-api-openapi.yml
  format: yaml
  label: Quiz.video Quizzes API
  slug: quiz-video-quizzes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-quizzes-api-openapi.yml
- filename: quiz-video-renders-api-openapi.yml
  format: yaml
  label: Quiz.video Renders API
  slug: quiz-video-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-renders-api-openapi.yml
- filename: quiz-video-status-api-openapi.yml
  format: yaml
  label: Quiz.video Status API
  slug: quiz-video-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-status-api-openapi.yml
- filename: quiz-video-templates-api-openapi.yml
  format: yaml
  label: Quiz.video Templates API
  slug: quiz-video-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quiz.video
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 07:34:49 2027 GMT
  host: quiz.video
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 16:31:04 2027 GMT
  host: www.quiz.video
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Quiz.video Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quiz.video, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Quiz.video
provider_slug: quiz-video
slug: quiz-video-domain-security
source_filename: quiz-video-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quiz.video\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 07:34:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.quiz.video\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 16:31:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quiz.video\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quiz-video/security/quiz-video-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Video
- Quiz
- Short-form
- Social Media
- Company
---
